# Kumustahan: OAuth 2.0 & WebRTC with Bonezegei Scripting Language

Laboratory Activity: OAuth 2.0 Authentication & WebRTC Video Calling (BSL v1.3.4)

## 1. Project Overview & Group Members

| Member | GitHub username | Contributions |
|---|---|---|
| _Full name_ | `@username` | _e.g. Login UI, OAuth setup_ |
| _Full name_ | `@username` | _e.g. Video grid + control bar_ |
| _Full name_ | `@username` | _e.g. Chat panel, responsive layout_ |
| _Full name_ | `@username` | _e.g. README, SSL setup, testing_ |
| _Full name_ | `@username` | _e.g. Demo recording, Git workflow_ |

## 2. Setup & Installation

1. **Install BSL v1.3.4** (Linux / Codespaces):
   ```bash
   wget https://github.com/bonezegei/Bonezegei_Scripting_Language/raw/refs/heads/main/Release/Latest/Bonezegei-x86.deb
   sudo apt update && sudo apt install -y ./Bonezegei-x86.deb
   bonezegei --version   # must print v1.3.4
   ```
   Windows: uninstall the old version, then install/update from the Microsoft Store.
2. **Clone and install packages**
   ```bash
   git clone <your-repo-url> && cd <your-repo>
   bzg install
   ```
3. **Create your local config** (never committed, see `.gitignore`):
   ```bash
   cp config.example.bzg config.bzg
   ```
   Fill in the Google and GitHub client IDs/secrets. For Codespaces, set `baseUrl`, `googleRedirectUri` and `githubRedirectUri` to your HTTPS URL.
4. **Generate a local certificate** (skip on Codespaces):
   ```bash
   mkdir -p cert
   openssl req -x509 -newkey rsa:4096 -keyout cert/key.pem -out cert/cert.pem -sha256 -days 365 -nodes -subj "/CN=localhost"
   ```
5. **Run**
   ```bash
   sudo bzg run    # port 443 needs sudo on Linux/macOS
   ```
   Open https://localhost and accept the self-signed certificate warning.

## 3. Code Implementation & UI Modifications

_Add short snippets and explanations for each:_

- **Login view** (`#login`): split-screen layout, provider buttons, `#session-status` spinner, `#error` banner.
- **Video call layout** (`#app`, `#videos`): CSS grid with `auto-fit`, tile badges, 4-column layout at 5+ participants.
- **Control bar**: `#join`, `#leave`, `#video-toggle`, `#audio-toggle`, `#chat-toggle`, with `.off` muted state.
- **Chat panel**: docked sidebar on desktop, slide-in drawer on mobile, bubble styling for `#chat-log`.
- **Backend changes to `app.bzg`**: _list any, or write "none"._

## 4. Terminal Output Logs

_Paste real output or screenshots of:_ `bonezegei --version`, `bzg install`, `bzg run`.

## 5. Screenshots

_Embed: redesigned login screen, Google login success, GitHub login success, multi-user call with chat._

## 6. Demo Video

_Link (Anyone with the link can view):_
