# ZM AI Beta (Rust)

Rust port of selected apps from `zm_ai_tool`: **TTS Studio** and **Video Studio**, with
**ChatGPT** and **Antigravity** account login as the LLM backends. One binary serves the API and
the embedded web UI, and behaves the same locally and when deployed.

## Status

| Phase | Scope | State |
|---|---|---|
| 0 | Workspace, Axum server, config, secure JSON store, SSE event bus, embedded UI | done |
| 1 | ChatGPT (Codex OAuth: browser + device code) and Antigravity (Google OAuth) login, models, streaming completions; Accounts UI | done |
| 2 | TTS Studio (CapCut, ElevenLabs, ffmpeg post-processing, SRT) | next |
| 3 | Media compose (images + audio + SRT → MP4 via ffmpeg) | planned |
| 4 | Video Studio (prompt templates, Series planner, 5-stage pipeline) | planned |

## Layout

```
crates/zm-core     config, atomic 0600 JSON storage, event bus
crates/zm-llm      ChatGPT + Antigravity providers (login, refresh, models, SSE streaming), LlmHub
crates/zm-server   Axum API + embedded web UI (binary: zm-ai)
web/               React 19 + Vite + Tailwind 4 UI
```

## Thiết lập tự động trên máy mới

**Bản app** — Trên macOS Apple Silicon, mở DMG và kéo ZM AI Studio vào Applications. Trên Windows x64, chạy Setup.exe. Nếu thiếu WebView2, lần khởi động đầu cần Internet. App đã có Whisper CLI.

**Bản dev** — Chạy một lần từ thư mục gốc của repo. Máy cần Internet và dung lượng trống để tải công cụ, thư viện và biên dịch.

- macOS Apple Silicon dùng `./setup.sh`. Nếu thiếu Command Line Tools, xác nhận cài đặt khi macOS hỏi.
- Windows x64 dùng `.\setup.ps1` trong PowerShell với App Installer (winget). Windows có thể yêu cầu quyền quản trị hoặc khởi động lại để hoàn tất Visual Studio Build Tools. Khi đó chạy lại script.

Script kiểm tra công cụ build, cài phần còn thiếu, cài phụ thuộc frontend, chuẩn bị `target/zm-tools` và biên dịch app dev. Mở `target/debug/zm-ai` (Windows thêm `.exe`) hoặc chạy `cargo run -p zm-server` để dùng web. Khi thiếu Bun trên macOS, script cài vào `~/.bun/bin`. Thêm đường dẫn này vào PATH nếu cần chạy Bun trực tiếp trong terminal mới.

Trong **Quản lý Plugin → Công cụ hệ thống**, kiểm tra, cài hoặc chọn công cụ trên máy. App ưu tiên cấu hình thủ công, sau đó tìm trên hệ thống và trong thư mục riêng. Lần đầu thiếu công cụ, app hiển thị dung lượng và cho phép ghi nhớ tự tải. Các gói được kiểm tra SHA-256 theo `scripts/tools.lock.json`.

Trên Debian/Ubuntu x64 hoặc ARM64, chạy `./setup.sh` để chuẩn bị máy chủ. Chạy các lệnh dưới cùng tài khoản và cùng `ZM_DATA` với máy chủ. Web công khai chỉ xem trạng thái. Giữ Host gốc và chuyển tiếp X-Forwarded-For khi dùng reverse proxy. Bảo vệ toàn bộ Studio sau lớp xác thực riêng nếu đưa lên Internet.

```sh
cargo xtask dev
cargo xtask doctor
cargo xtask tools list
cargo xtask tools install --missing
cargo xtask tools repair
cargo xtask tools path ffmpeg /usr/local/bin/ffmpeg
cargo xtask test
```

Kiểm thử trình duyệt với Chrome và máy chủ đang chạy bằng `cd web && bun tests/studio.ts`. Đặt `ZM_TEST_URL` nếu dùng cổng khác 8881. Xem [hướng dẫn đóng gói](.github/BUILD.md).

## Run

```bash

(cd web && bun install && bun run build)  # build UI (embedded into the binary)
cargo run --release -p zm-server          # http://127.0.0.1:8881
```

UI development with hot reload: run the server, then `cd web && bun run dev` (http://localhost:5173,
`/api` is proxied to `ZM_API`, default `http://127.0.0.1:8881`).

## Login behaviour

| Provider | Local (`localhost`) | Web (remote host) |
|---|---|---|
| ChatGPT | Popup to auth.openai.com, loopback callback on `127.0.0.1:1455` (falls back to device code if the port is busy) | Device code: open `auth.openai.com/codex/device` and enter the code |
| Antigravity | Popup to Google, callback `/api/oauth/google/callback` completes automatically | Google redirects to a `localhost` URL; paste that URL back into the app (or set `ZM_GOOGLE_OAUTH_REDIRECT_URI` for your own OAuth client) |

Tokens are stored under `$ZM_DATA/auth/` (mode 0600, atomic writes). Access tokens are refreshed
automatically (ChatGPT: under 60s left; Google: under 15 min left).

### First run on another computer

Open **Tài khoản AI → Cài đặt** on the local machine. Antigravity, ElevenLabs and proxy settings apply immediately and are stored under `data/auth/integrations.json`. The **Hệ thống** tab saves host, port, data directory and log settings in `zm-settings.json` for the next launch. Changing the directory does not move existing data. Keep credentials and runtime files outside Git.



## API (Phase 1)

| Method | Path | Notes |
|---|---|---|
| GET | `/api/health`, `/api/env` | `env.mode` = `local` \| `web` |
| GET | `/api/llm/providers` | status + accounts per provider |
| GET | `/api/llm/{provider}/models?accountId=` | |
| POST | `/api/llm/complete` | `{provider, model?, system?, messages[], thinking?, accountId?, mode?}` → SSE `content`/`reasoning`/`image`/`usage`/`done`/`error` |
| POST | `/api/llm/chatgpt/login` | `{mode: auto\|browser\|device}` |
| GET/DELETE | `/api/llm/chatgpt/login/{id}` | poll / cancel |
| GET | `/api/llm/chatgpt/usage?accountId=` | plan + rate-limit windows |
| DELETE | `/api/llm/chatgpt/accounts/{id}` | sign out |
| POST | `/api/llm/antigravity/login` | `{authUrl, state, redirectUri, manualCallbackRequired}` |
| GET/DELETE | `/api/llm/antigravity/login/{state}` | poll / cancel |
| POST | `/api/llm/antigravity/exchange` | `{state, callbackUrl}` (manual paste) |
| POST | `/api/llm/antigravity/accounts/{id}/select` | set active |
| DELETE | `/api/llm/antigravity/accounts/{id}` | sign out |
| GET | `/api/events?topics=llm` | realtime SSE |

## Test

```bash
cargo test --workspace
(cd web && bun run typecheck)
```

## Lồng tiếng video

Open `/?page=dubbing` (legacy `/?page=audio` links still work). Transcribe a video or import indexed SRT, review Vietnamese dialogue, select a background mix and export MP4. Translation and automatic casting send dialogue text to the selected AI provider on request. Casting infers speakers from text, so review each line. Edit a role name to reassign a cue and select one voice per role. Export or import the JSON cast in the same cue order as the SRT.

- Install FFmpeg and FFprobe on PATH. Dubbing sends dialogue to CapCut for voice synthesis. The source video stream must be MP4-compatible.
- Manual builds without the tool bundle require [whisper.cpp](https://github.com/ggml-org/whisper.cpp) with `whisper-cli` on PATH or under `$ZM_DATA/dub-tools/build/bin/`. Place the [base model](https://huggingface.co/ggerganov/whisper.cpp/resolve/main/ggml-base.bin) at `$ZM_DATA/dub-tools/ggml-base.bin`. These are separate from the project source.
- Batch mode accepts up to 8 GiB including multipart overhead and four hours per video. Pick videos and optional SRT files with matching stems. Save 1–16 named roles in a browser preset. Each upload snapshots its own role mapping. Without AI, the first role reads all lines unless changed in review.
- Recognition and background extraction run in two-minute segments. Translation and casting use batches of 32 cues with six previous lines of context. Review is enabled by default. Check speaker assignments and boundaries before approving. Mono sections in split mode keep only the dub.
- Jobs run serially in the server process. Use Continue after a restart or failure. Uploads must finish before closing the tab. Completed checkpoints are per video. After an interruption, editing a draft retains completed audio up to the first changed cue. Resubmitting a finished project starts synthesis over. Keep a single server process per data directory. Job IDs and presets are saved in this browser. Source and results remain in `$ZM_DATA/dubbing` until deleted. Allow disk space for the input, output and up to about 1 GiB/hour of temporary PCM. Keep access to the server and job URLs private.
- The single-video editor is intended for smaller uploads (512 MiB) and sends its full script to AI at once. For long scripts use batch mode. Both modes support up to 15,000 non-overlapping cues. Shorten any line requiring more than 2.5× acceleration.

Optional audio tools use local Rust DSP.

- Voice Clean estimates stationary noise from spectral power quantiles.
- Music Splitter estimates centered content and subtracts it from each stereo channel. Centered instruments may be included. Mono and identical channels are rejected.
- Voice Lock compares short log spectral profiles with a reference and applies complementary gain envelopes. It is experimental, can confuse similar voices and cannot unmix simultaneous speakers.

The separate audio tools process one request at a time, up to 512 MiB total and 10 minutes of source audio. Voice Lock uses the first 30 seconds of the reference. Download WAV tracks before leaving the page. Temporary results expire after one hour. Media is sent to the ZM server, so use a trusted deployment.

## License

The project source is licensed under the [Apache License 2.0](LICENSE). Third-party dependencies and external programs retain their own licenses.

### SEO cho bản triển khai công khai

Khi build, thay tên miền ví dụ bằng tên miền HTTPS thật của Studio (không kèm đường dẫn).

```bash
(cd web && ZM_SITE_URL=https://studio.example.com bun run build)
cargo build --release -p zm-server
```

Vite dùng tên miền này để tạo canonical, og:url và sitemap cho trang chủ cùng hai bài hướng dẫn. Nếu bỏ qua ZM_SITE_URL, bản build không ghi tên miền hoặc sitemap. Sau khi triển khai binary mới, kiểm tra /robots.txt và gửi /sitemap.xml trong Google Search Console. Chỉ mục tìm kiếm không thay thế kiểm soát truy cập vào Studio và API.

### Ứng dụng Windows và macOS

Bản desktop chạy Rust và giao diện trong cùng ứng dụng. Bản web giữ liên kết tải xuống. Trên desktop, **Mở thư mục** chọn tệp có sẵn trong Finder hoặc Explorer. Các tệp lời thoại SRT và phân vai JSON tạo từ trình soạn thảo được ghi vào `data/exports`. Kết quả WAV tạm trong Audio Tools vẫn hết hạn sau một giờ.

- Dùng `cargo xtask build macos` hoặc `cargo xtask build windows` trên máy Mac đã chuẩn bị công cụ đóng gói.
- Thư mục cấu hình là `~/Library/Application Support/ZM AI Studio` trên macOS và `%LOCALAPPDATA%\ZM AI Studio` trên Windows. Mở **Tài khoản AI → Cài đặt → Hệ thống** để đổi thư mục dữ liệu.
- App chỉ lắng nghe trên 127.0.0.1, mặc định cổng 8882. Có thể đổi bằng `ZM_DESKTOP_PORT`. Đóng cửa sổ sẽ dừng tiến trình xử lý của app.
