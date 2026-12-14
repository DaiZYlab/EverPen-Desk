<p align="center"><img src="assets/icon.png" width="112" alt="EverPen Desk icon"></p>
<h1 align="center">EverPen Desk</h1>
<p align="center">Your handwriting. Your Mac.</p>
<p align="center">A standalone Bluetooth companion for compatible EverPEN smart pens.</p>
<p align="center"><a href="https://github.com/DaiZYlab/EverPen-Desk/releases/tag/v0.4.1">Download v0.4.1 preview</a> · <a href="QUICKSTART.md">Getting started</a> · <a href="https://github.com/DaiZYlab/EverPen-Desk/issues">Report an issue</a></p>

## What it does

- Connects directly to the pen over Bluetooth, without running the Yinxiang app.
- Displays live handwriting and downloads stored notes to your Mac.
- Organizes handwriting by the paper's page identifier.
- Recognizes handwriting locally, with English, Chinese, and mixed-language options.
- Lets you edit, copy, and save the transcription.
- Shares the original handwriting image and transcription through OneNote's Mac share extension.
- Exports PNG images, SVG handwriting, and UTF-8 text.
- Restores the last notebook session and edited transcriptions when you reopen the app.

## Download and install

Get the **Apple Silicon** ZIP or DMG from [Releases](https://github.com/DaiZYlab/EverPen-Desk/releases/tag/v0.4.1). Open the DMG and drag **EverPen Desk.app** to Applications, or unzip the ZIP and move the app there.

**This is an early, ad-hoc-signed preview. It is not Developer ID signed or notarized by Apple.** macOS may block a downloaded copy. Review [Apple's guidance for opening apps safely](https://support.apple.com/en-us/102445) and open only software you trust. There is no installer that changes system security settings.

SHA-256 checksums are included with the release.

## Compatibility

| Component | Current support |
|---|---|
| Mac | Apple Silicon (arm64); Intel is not included |
| macOS | Build targets macOS 14+; tested on macOS 27.2.1. Older versions have not been validated. |
| Pen | Tested with a pen identifying its firmware as `YX-201-BT-R11` |
| Paper | Compatible coded smart notebook required |
| Recognition | PencilKit on macOS 27+ when available; local Vision OCR fallback |
| OneNote | Microsoft OneNote for Mac installed, signed in, with its share extension enabled |

Other EverPEN models and firmware versions have not been verified. Ordinary paper cannot provide the pen's optical position codes. Recognition can misread handwriting, scientific terms, and numbers; review the text before using it.

## Privacy and local files

Capture and recognition work locally. The app does not implement notebook uploads or telemetry. OneNote sharing is an explicit action handled by the installed OneNote app and the destination account you select.

Session data and captures are stored under `~/Library/Application Support/EverPenDesk/`. These are ordinary local files, not an encrypted vault. The download package contains the application and getting-started instructions only—no notebook recordings, handwriting samples, account information, or saved session.

## Preview limitations

- Downloads have stop controls but no automatic reconnect/resume.
- Handwriting decoding is tailored to the observed pen format; some transition points are simplified.
- OneNote receives an image plus text, not editable OneNote ink strokes.
- No OCR accuracy guarantee, PDF export, pen firmware update, or pen-data deletion.

This is an independent application, not affiliated with or endorsed by Yinxiang, Evernote, Microsoft, or Apple. Product names belong to their respective owners.

## Developer

Developed by **Zhiyu Dai (DaiZYlab)**.

GitHub profile: [github.com/DaiZYlab](https://github.com/DaiZYlab)

## About this repository

This is the public **download, documentation, and issue-tracking** repository. Application source code is not included and remains private. Please do not attach real lab notes, personal handwriting, or account details to public issues; describe the problem and use a non-sensitive test sample if needed.

---

## 中文简介

EverPen Desk 是一个独立的 Mac 智能笔应用，可直接连接兼容的 EverPEN，显示实时笔迹、下载离线笔记、本机识别手写文字，并分享至 OneNote。

目前提供 Apple Silicon 预览版，已测试固件 `YX-201-BT-R11`。需要配套点阵笔记本。识别结果可编辑，专业术语和数字请人工校对。当前安装包尚未经过 Apple 公证，安装前请阅读上面的说明。

本仓库仅公开安装包、使用说明和问题反馈；不公开源代码，也不包含任何用户笔记或测试数据。
