# Kumustahan: OAuth 2.0 & WebRTC with Bonezegei Scripting Language

Laboratory Activity: OAuth 2.0 Authentication & WebRTC Video Calling (BSL v1.3.4)  
Individual submission based on [msuiit-ph/BSL_OAuth_and_WebRTC](https://github.com/msuiit-ph/BSL_OAuth_and_WebRTC/tree/main), configured for GitHub Codespaces with Google OAuth 2.0, GitHub OAuth, and WebRTC video/chat.

## 1. Project Overview & Group Members

| Member | GitHub username | Contributions |
| --- | --- | --- |
| Josh Zechariah Lozano | `@zee7315` | Solo implementation: BSL v1.3.4 setup, Google & GitHub OAuth configuration, `config.bzg` / `.gitignore` secret hygiene, Codespaces `Origin` fix in `app.bzg`, UI redesign in `public/index.html`, testing, `README.md`, and demo recording |

## 2. Setup & Installation

1. **Install BSL v1.3.4** (Linux / GitHub Codespaces):
   ```bash
   wget [https://github.com/bonezegei/Bonezegei_Scripting_Language/raw/refs/heads/main/Release/Latest/Bonezegei-x86.deb](https://github.com/bonezegei/Bonezegei_Scripting_Language/raw/refs/heads/main/Release/Latest/Bonezegei-x86.deb)
   sudo apt update && sudo apt install -y ./Bonezegei-x86.deb
   bonezegei --version # must print v1.3.4
   rm Bonezegei-x86.deb