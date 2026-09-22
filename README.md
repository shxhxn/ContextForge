# ContextForge

![Version](https://img.shields.io/badge/version-1.0.0-2563eb)
![Platform](https://img.shields.io/badge/platform-Windows-0078d4)
![License](https://img.shields.io/badge/license-MIT-22c55e)

**Turn a codebase into structured, token-conscious context for AI coding assistants.**

ContextForge is a lightweight Windows desktop tool that scans a project and exports its directory structure and selected file contents in a clean format for ChatGPT, Claude, Gemini, DeepSeek, and other large language models.

## Why it exists

Giving an AI assistant useful project context often means opening many files, copying them one at a time, and manually explaining how the repository is organized. ContextForge packages that context into a consistent export so you can spend less time preparing prompts and more time working on the code.

## Features

- Export an entire project
- Export only selected files
- Copy the project tree separately
- Use token-saving output options
- Copy generated context to the clipboard
- Process files locally
- Work with most text-based programming languages and LLM interfaces

## Preview

![ContextForge project selection](screenshots/ContextForge%20screenshot%201.png)

![ContextForge export options](screenshots/ContextForge%20screenshot%203.png)

## Download and run

1. Download `ContextForge.exe` from this repository.
2. Run the executable on Windows 10 or Windows 11.
3. Select a project folder.
4. Choose the files or export mode you want.
5. Review the generated context before copying it into an AI assistant.

No account or API key is required.

## Privacy

Project scanning and export generation run locally. ContextForge does not need to upload your files to a hosted service. The content leaves your machine only when you choose to paste or upload an export elsewhere.

Always review generated context before sharing it, especially when a repository contains credentials, environment files, private keys, customer data, or proprietary source code.

## Platform support

| Platform | Status |
|---|---|
| Windows 10/11 | Supported |
| macOS | Not available yet |
| Linux | Not available yet |

## Repository scope

This repository currently distributes the compiled Windows application and screenshots. The application source code is not included here.

## License

Distributed under the [MIT License](LICENSE).
