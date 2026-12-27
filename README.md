# YOET VoiceLink

> 在 Android 上把麦克风收录的对话翻译成悬浮字幕，也能框选屏幕上的外文，或直接翻译相册图片和照片。字幕可以拖动，方便避开游戏按钮或视频画面。图片文字由 ML Kit 在本机识别，翻译需使用自己的 DeepSeek API 密钥。  
> Real-time voice, screen, and image translation for Android

[中文](#中文) · [English](#english)

**版本 / Version:** 0.19.0 (26)  
**包名 / Package:** `com.yoet.voicelink`  
**系统 / Android:** 8.0+ (minSdk 26 / targetSdk 35)  
**大小 / Size:** ~21.0 MB  
**下载 / Download:** [YOET VoiceLink_0.19.0.apk](./YOET%20VoiceLink_0.19.0.apk)  
**SHA-256:** `4b9f0a9bb3e627e4ac458162e3296f864586c932d9cc2bc8e7d6649ded611b23`

---

## 中文

### 简介

YOET VoiceLink 把语音、屏幕和图片翻译放进同一个 Android 应用里。它可以用麦克风采集语音并实时翻译成字幕，可以用系统录屏识别屏幕上的文字并翻译，也可以拍照或从相册选图做 OCR 翻译；译文显示在可拖动、可调整样式的悬浮字幕 HUD 中。

语音识别、翻译和语音合成调用 DeepSeek 接口，需要填写自己的 API Key；屏幕和图片文字由 ML Kit 在本地做 OCR。

### 功能

- **实时语音翻译**：前台服务采集麦克风，经过静音检测分段后调用 DeepSeek ASR，识别文本再翻译并在悬浮字幕中显示；可选 TTS 朗读。
- **屏幕实时翻译**：通过系统录屏授权采集画面，支持全屏或框选区域；先由 ML Kit 在本地 OCR，再调用 DeepSeek 翻译，译文显示在 HUD。
- **单次框选翻译**：使用已保存或临时框选的区域，授权一次后翻译当前内容并结束，适合临时看一段文字。
- **拍照 / 选图翻译**：调用相机拍照或从相册选择图片，识别文字并翻译；预览不保存原图。
- **悬浮字幕 HUD**：单窗口可交互悬浮窗，可拖动、调整宽度、字号、行数和透明度；支持暂停/继续、停止、收藏和查看历史。
- **上下文翻译**：翻译时结合上下文；内置 Minecraft 术语表和游戏模式，适合游戏内聊天、任务和物品名称翻译。
- **多语言方向**：设置中可切换目标语言，支持中→英、英→中等方向。
- **历史与统计**：保存翻译历史，记录语音段数、翻译次数、耗时和错误统计，方便检查运行情况。
- **诊断页**：查看麦克风、录屏、悬浮窗、HUD 状态和运行日志，便于定位权限或后台限制问题。
- **TTS 语音播放**：支持把译文通过 DeepSeek TTS 合成并播放；可在设置中关闭 TTS 总开关。

### 适用场景

- 看外语视频、直播或游戏时，把语音实时转成中文字幕。
- 游戏或应用界面里出现外语文本时，用屏幕翻译或框选翻译快速看懂。
- 看外文菜单、路牌、说明书时，用拍照或选图翻译。
- 在 Minecraft 等游戏里翻译聊天、任务提示和物品名称，内置术语表可减少误译。

### 使用方法

1. 安装 APK。
2. 打开设置，填写 DeepSeek API Key；接口地址默认为 `https://api.deepseek.com`。
3. 授予所需权限：悬浮窗、麦克风、相机；使用屏幕翻译时按系统提示同意录屏。
4. 按需选择功能：
   - **实时语音翻译**：开始监听后说话，HUD 会显示识别和翻译结果；可随时暂停或停止；
   - **屏幕实时翻译**：开始后选择全屏或区域识别，等待 OCR 与翻译结果；
   - **拍照 / 选图翻译**：拍摄或选择图片，点击「识别文字并翻译」；
   - **单次框选翻译**：框选一次后自动翻译并结束。
5. 在 HUD 上可拖动位置、调整样式，或停止/继续；历史记录中可回看之前的译文。

### 权限说明

| 权限 | 用途 |
|---|---|
| `RECORD_AUDIO` / `FOREGROUND_SERVICE_MICROPHONE` | 采集语音并保持实时识别 |
| `CAMERA` | 拍照翻译 |
| `FOREGROUND_SERVICE_MEDIA_PROJECTION` | 系统录屏用于屏幕实时翻译 |
| `SYSTEM_ALERT_WINDOW` | 显示悬浮字幕 HUD |
| `POST_NOTIFICATIONS` | 前台服务和翻译状态通知 |
| `INTERNET` / `ACCESS_NETWORK_STATE` | 调用 DeepSeek 接口 |
| `WAKE_LOCK` | 保持识别与播放过程运行 |
| `REQUEST_IGNORE_BATTERY_OPTIMIZATIONS` | 请求关闭省电限制，避免后台识别被中断 |

### 常见问题

**Q：没有 API Key 可以用吗？**  
A：可以打开 OCR 和界面，但语音识别、翻译、TTS 需要 API Key；未配置时翻译不会执行。

**Q：屏幕翻译启动失败或没有画面？**  
A：确认已授予系统录屏权限，并允许应用在后台运行；部分系统会在每次开始时重新确认录屏授权。

**Q：语音识别中途停了？**  
A：检查麦克风权限、通知权限和省电策略；部分系统会限制后台麦克风，可在系统设置中把应用设为不受限制。

**Q：语音和文字会被发送到哪里？**  
A：语音识别、翻译和 TTS 请求会发送到 DeepSeek 接口；OCR 在本地 ML Kit 完成。屏幕翻译只识别文字，不保存截图。

**Q：TTS 没有声音？**  
A：确认 TTS 总开关已打开、API Key 有效，并检查是否被其他应用占用音频焦点。

### 版本信息

- 版本：0.19.0（versionCode 26）
- 包名：`com.yoet.voicelink`
- APK：`YOET VoiceLink_0.19.0.apk`
- APK 大小：20,987,185 字节（约 21.0 MB）
- SHA-256：`4b9f0a9bb3e627e4ac458162e3296f864586c932d9cc2bc8e7d6649ded611b23`

### 使用提示

- 语音识别、翻译和 TTS 需要你自己提供 DeepSeek API Key，产生的额度消耗由你的账号承担。
- 屏幕翻译只识别文字，不保存截图；图片预览不保存原图。
- 本仓库提供编译好的 APK 与说明，不包含源代码。

---

## English

### Overview

YOET VoiceLink brings voice, screen, and image translation into a single Android app. It can capture microphone audio and translate it into live subtitles, capture the screen to OCR and translate on-screen text, or take a photo/pick an image for OCR translation. Results appear in a draggable, customizable subtitle HUD.

Speech recognition, translation, and speech synthesis use DeepSeek APIs and require your own API key; screen and image text are processed by ML Kit OCR on-device.

### Features

- **Live voice translation**: a foreground service captures microphone audio, segments it with voice-activity detection, sends it to DeepSeek ASR, translates the text, and displays subtitles in the HUD; optional TTS playback.
- **Live screen translation**: uses the system screen-capture consent flow, supports full-screen or selected regions, runs ML Kit OCR locally, then translates with DeepSeek and shows results in the HUD.
- **One-shot region translation**: translates a selected region once and stops, useful for a quick look at a line of text.
- **Camera / gallery translation**: take a photo or pick an image, recognize the text, and translate it; previews do not save the original image.
- **Subtitle HUD**: a single interactive overlay window that can be dragged and resized, with adjustable width, font size, line count, and opacity; supports pause/resume, stop, favorites, and history.
- **Context-aware translation**: uses surrounding context; includes a Minecraft glossary and game mode for chat, quests, and item names.
- **Language direction**: switch target languages in settings, including Chinese→English and English→Chinese.
- **History and stats**: stores translation history and records speech segments, translation count, latency, and errors.
- **Diagnostics**: view microphone, screen capture, overlay, HUD status, and runtime logs to diagnose permission or background restrictions.
- **TTS playback**: translates can be synthesized and played through DeepSeek TTS; a global TTS switch is available in settings.

### Use cases

- Watching foreign-language videos, streams, or games with live subtitles.
- Reading foreign text inside a game or app using screen translation or region selection.
- Understanding menus, signs, or manuals with photo/gallery translation.
- Translating Minecraft chat, quests, and item names with the built-in glossary.

### Getting started

1. Install the APK.
2. Open Settings and enter your DeepSeek API key; the default endpoint is `https://api.deepseek.com`.
3. Grant overlay, microphone, and camera permissions; when using screen translation, accept the system screen-capture prompt.
4. Choose a mode:
   - **Live voice translation**: start listening and speak; the HUD shows recognition and translation results, and can be paused or stopped;
   - **Live screen translation**: start, choose full screen or a region, and wait for OCR/translation;
   - **Camera / gallery translation**: take or pick an image, then tap "Recognize and translate";
   - **One-shot region translation**: select a region once; translation runs and ends automatically.
5. Drag or restyle the HUD, pause/resume it, and review earlier results in History.

### Permissions

| Permission | Purpose |
|---|---|
| `RECORD_AUDIO` / `FOREGROUND_SERVICE_MICROPHONE` | Capture voice and keep live recognition running |
| `CAMERA` | Photo translation |
| `FOREGROUND_SERVICE_MEDIA_PROJECTION` | System screen capture for live translation |
| `SYSTEM_ALERT_WINDOW` | Show the subtitle HUD |
| `POST_NOTIFICATIONS` | Foreground service and translation notifications |
| `INTERNET` / `ACCESS_NETWORK_STATE` | Call DeepSeek APIs |
| `WAKE_LOCK` | Keep recognition/playback active |
| `REQUEST_IGNORE_BATTERY_OPTIMIZATIONS` | Ask to disable battery restrictions for background recognition |

### FAQ

**Q: Can I use it without an API key?**  
A: The app opens and OCR works, but speech recognition, translation, and TTS require an API key. Without one, translation is skipped.

**Q: Screen translation fails to start or shows nothing.**  
A: Make sure screen-capture permission is granted and the app may run in the background. Some systems re-confirm screen capture every time.

**Q: Voice recognition stops midway.**  
A: Check microphone permission, notifications, and battery optimization. Some systems restrict background microphone access; allow unrestricted background use if needed.

**Q: Where do voice and text go?**  
A: Speech recognition, translation, and TTS requests are sent to DeepSeek. OCR runs locally with ML Kit. Screen translation recognizes text only and does not save screenshots.

**Q: No sound from TTS.**  
A: Check that the global TTS switch is on, the API key is valid, and another app has not taken audio focus.

### Build information

- Version: 0.19.0 (versionCode 26)
- Package: `com.yoet.voicelink`
- APK: `YOET VoiceLink_0.19.0.apk`
- APK size: 20,987,185 bytes (~21.0 MB)
- SHA-256: `4b9f0a9bb3e627e4ac458162e3296f864586c932d9cc2bc8e7d6649ded611b23`

### Usage notes

- Speech recognition, translation, and TTS require your own DeepSeek API key; usage is billed to your account.
- Screen translation recognizes text only and does not save screenshots; image previews are not saved.
- This repository provides the compiled APK and documentation only; source code is not included.

---

> 功能说明基于 APK 解包信息整理，未修改应用二进制。 / Feature descriptions are based on APK inspection; the app binary is unmodified.
