# YOET VoiceLink

> 实时语音、屏幕与图片翻译 · Android 应用

- **版本**：0.19.0（versionCode 26）
- **包名**：`com.yoet.voicelink`
- **安装包**：[YOET VoiceLink_0.19.0.apk](./YOET%20VoiceLink_0.19.0.apk)（约 21.0 MB）
- **系统要求**：Android 8.0+（minSdk 26 / targetSdk 35）
- **SHA-256**：`4b9f0a9bb3e627e4ac458162e3296f864586c932d9cc2bc8e7d6649ded611b23`

## 功能

- **实时语音翻译**：前台服务采集麦克风音频，按静音段切分后调用 DeepSeek ASR 识别、翻译，把译文显示在悬浮字幕里；支持语音合成播放（TTS）。
- **屏幕实时翻译**：通过系统录屏授权采集屏幕，框选识别区域后用 ML Kit 做离线 OCR，再调用 DeepSeek 翻译，以悬浮 HUD 显示。
- **拍照 / 选图翻译**：使用相机拍照或从相册选择图片，先 OCR 再翻译。
- **悬浮字幕 HUD**：可拖动、可调宽度/字号/行数/透明度，支持暂停与继续、收藏、历史记录；HUD 是单窗口可交互悬浮窗。
- **上下文翻译**：结合上下文进行翻译；内置 Minecraft 术语表和游戏模式，适合游戏内文字翻译。
- **智能识屏 / 信息提取**：对识别出的屏幕文字做摘要或提取（应用会提示未接入视觉模型时只基于 OCR 文本处理）。
- **辅助功能**：运行统计、历史记录、诊断报告、体验实验室，以及 ColorOS 流体云通知等实验性能力。

## 使用方法

1. 安装 APK，并在设置页填写自己的 **DeepSeek API Key**（接口地址默认 `https://api.deepseek.com`）。
2. 按需授予悬浮窗、麦克风、相机和录屏权限。
3. 在首页选择：
   - **实时语音翻译**：开始监听后说话，等待识别与翻译结果显示在 HUD；
   - **屏幕实时翻译**：开始前会请求系统录屏授权，并进入框选/全屏识别；
   - **拍照 / 选图翻译**：拍摄或选择图片后点击「识别文字并翻译」。
4. 未填写 API Key 时，OCR 仍可工作，但不会调用云端识别与翻译。

## 权限说明

| 权限 | 用途 |
|---|---|
| `RECORD_AUDIO` / `FOREGROUND_SERVICE_MICROPHONE` | 采集语音、实时识别 |
| `CAMERA` | 拍照翻译 |
| `FOREGROUND_SERVICE_MEDIA_PROJECTION` | 录屏做屏幕实时翻译（使用系统 MediaProjection 授权） |
| `SYSTEM_ALERT_WINDOW` | 显示悬浮字幕 HUD |
| `POST_NOTIFICATIONS` | 前台服务与翻译状态通知 |
| `INTERNET` / `ACCESS_NETWORK_STATE` | 调用 DeepSeek 接口 |
| `WAKE_LOCK` | 保持识别与播放过程运行 |

## 说明

- 语音识别、翻译和语音合成使用 DeepSeek 云端接口，需要你自己提供 API Key，产生的额度消耗由你的账号承担。
- 屏幕翻译只识别文字，不保存截图；图片预览也不保存原图。
- 部分 HUD / 流体云能力仍属实验功能，不同系统版本上的表现可能不同。
- 本仓库提供编译好的 APK 与说明，不包含源代码。
