<div align="center">
  <img src="logo.png" width="200" title="Labide" alt="Labide"/>
  
  # labide
  
  ### Experimental Remote IDE for iOS
  
  **Full-featured development environment with SSH, Terminal, Code Editor, Browser, and AI Assistant — all in one native app.**
  
  [![App Store](https://img.shields.io/badge/App%20Store-Download-007AFF?style=for-the-badge&logo=apple&logoColor=white)](https://apps.apple.com/ru/app/labide-remote-dev-studio/id6755946166)
  [![Platform](https://img.shields.io/badge/platform-iOS%2017%2B%20%7C%20iPadOS%2017%2B-000000?style=for-the-badge&logo=apple&logoColor=white)](https://apps.apple.com/ru/app/labide-remote-dev-studio/id6755946166)
  [![Built with SwiftUI](https://img.shields.io/badge/Built%20with-SwiftUI-F05138?style=for-the-badge&logo=swift&logoColor=white)](#)
  
  <br/>
  
  [Features](#-features) • [AI Assistant](#-ai-assistant) • [Getting Started](#-getting-started) • [FAQ](#-faq)
  
</div>

---

## 🚀 Overview

**labide** transforms your iPhone and iPad into a powerful remote development workstation. Connect to your servers via SSH, run terminal commands, edit code, preview web applications, and leverage AI assistants — all from a single, beautifully designed native iOS application.

---

## ✨ Features

### 🔐 SSH & Multi-Terminal
- **Multiple simultaneous SSH connections** with password and key-based authentication
- **Tabbed terminal interface** powered by SwiftTerm for native performance
- **Bonjour auto-discovery** for devices on your local network
- **Persistent sessions** that survive app backgrounding

### 📝 Code Editor
- **VS Code-style syntax highlighting** for 100+ languages (soon)
- **File browser** with create, edit, delete, and rename operations
- **Quick navigation** through project structure
- **Remote file management** directly on your server

### 🌐 Browser with Port Forwarding
- **SSH port forwarding** built right into the browser
- **Test localhost apps** running on remote servers directly on your device
- **Multiple tabs** with session management
- **DevTools integration** for web debugging
- **Element picker** — select any page element and extract full HTML with styles

### 📱 Built-in Apps
| App | Description |
|-----|-------------|
| **Git Client** | Full-featured Git. Branch management, staging, commits, push/pull |
| **Remote Control** | Control your computer via SSH: touchpad, volume, media controls |
| **System Monitor** | Real-time monitoring: CPU, RAM, processes |
| **Network Scanner** | Automatic SSH server discovery on local network |

---

## 🤖 AI Assistant

lab integrates directly with AI coding assistants (OpenAI Codex, Anthropic Claude soon), running them **on your remote server** via SSH.

### How It Works

1. Connect to your server via SSH
2. Start an AI assistant session
3. Ask questions or request code changes in natural language
4. AI executes commands, edits files, and shows results — all within the app

---

## 📦 Getting Started

### Requirements
- iOS 17.0+ / iPadOS 17.0+
- SSH access to a remote server (**macOS** or **Linux**; Windows is not currently supported)
- (Optional) AI CLI tools installed on your server for AI assistant features

### Installation

<a href="https://apps.apple.com/ru/app/labide-remote-dev-studio/id6755946166">
  <img src="https://developer.apple.com/assets/elements/badges/download-on-the-app-store.svg" alt="Download on the App Store" height="50">
</a>

### Quick Start

1. **Add Connection** — Enter your server's hostname, port, and credentials
2. **Connect** — Tap to establish an SSH session
3. **Work** — Use Terminal, Editor, Browser, Git, or AI Assistant tabs
4. **Port Forward** — Set up tunnels to preview web apps in the built-in browser

---

## ❓ FAQ

<details>
<summary><strong>Does lab store my credentials?</strong></summary>

Credentials are stored securely in the iOS Keychain. Private keys never leave your device.
</details>

<details>
<summary><strong>Which AI assistants are supported?</strong></summary>

Lab integrates with OpenAI Codex. You install these tools on your remote server; lab communicates with them via SSH.
</details>

---

## 🔗 Links

- **Website**: [labide.org](https://labide.org)
- **App Store**: [Download](https://apps.apple.com/ru/app/labide-remote-dev-studio/id6755946166)
- **Support**: [Contact Us](support@labide.org)

---

## 📄 Legal

- [Privacy Policy](https://labide.org/privacy)
- [Terms of Service](https://labide.org/terms)

---

<div align="center">
  
  **labide** — Code anywhere. From anywhere.
  
  Made with ❤️ in SwiftUI
  
  © 2025 labide. All rights reserved.
  
</div>
