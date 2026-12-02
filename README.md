# Mascotte-Claude-Code-for-Mac


\<p align="center">   \<strong>A little desktop companion for your Mac.\</strong> \</p>

\<p align="center">   \<img src="[https://img.shields.io/badge/Platform-macOS-black?logo=apple](https://img.shields.io/badge/Platform-macOS-black?logo=apple)" />   \<img src="[https://img.shields.io/badge/Language-Swift-orange?logo=swift](https://img.shields.io/badge/Language-Swift-orange?logo=swift)" />   \<img src="[https://img.shields.io/badge/Status-Development-blue](https://img.shields.io/badge/Status-Development-blue)" />   \<img src="[https://img.shields.io/badge/License-MIT-green](https://img.shields.io/badge/License-MIT-green)" /> \</p>

 A cute animated desktop companion for macOS that lives on your desktop and reacts to your AI activity.

It can detect when supported AI tools are working and show it through its animations and behavior.

## ✨ Features

- 🐾 Animated pixel-art mascot.
- 🤖 Detects activity from Claude and ChatGPT desktop apps.
- 💻 Supports Claude Code and Codex activity detection.
- 👀 Lives on your Mac desktop.
- 😠 Make the mascot angry.
- 🪟 Call the mascot to the front window.
- 👻 Show or hide the mascot.
- 🧪 Test mode to simulate AI activity.
- 📌 Convenient macOS menu bar controls.

## 📥 Installation

### Requirements

- A Mac running macOS.
- Xcode Command Line Tools.
- Swift compiler.

### Build from source

1. Download or clone this repository:

   ```bash
   git clone https://github.com/YOUR_USERNAME/Mascotte.git
   ```

2. Enter the project folder:

   ```bash
   cd Mascotte
   ```

3. Run the build script:

   ```bash
   chmod +x build.sh
   ./build.sh
   ```

4. That's it! Mascotte.app will be compiled and launched automatically.

## 🛠️ Technologies

- Swift
- AppKit
- macOS system APIs
- Pixel-art sprites
- Process activity monitoring

## 🤖 AI Activity Detection

Mascotte can detect AI activity using:

- Recent Claude Code session log updates.
- Recent Codex session log updates.
- CPU activity from the Claude desktop app.
- CPU activity from the ChatGPT desktop app.

Activity detection is based on local system information and does not require an API key.

**Note:** Activity detection is approximate and may not recognize every AI interaction.

## 📁 Project Structure

```text
Mascotte/
├── Sources/
│   ├── main.swift
│   ├── Mascot.swift
│   ├── Sprites.swift
│   ├── AIMonitor.swift
│   └── WindowTracker.swift
└── build.sh
```

## 🔒 Privacy

Mascotte monitors local application activity and selected local session-file timestamps to estimate when supported AI tools are working.

It does not require an external AI API key.

## 🚀 Roadmap

- [ ] More mascot animations.
- [ ] Customization options.
- [ ] More AI integrations.
- [ ] Additional desktop interactions.
- [ ] Improved activity detection.

## 📜 License

This project is released under the MIT License.

---

\<p align="center">
&#x20; Made with ❤️ and Swift.
\</p>
