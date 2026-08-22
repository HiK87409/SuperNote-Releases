# SuNote-Releases

SuNote 桌面端**公开安装包与更新清单**仓库。

## 最新版本

**[v0.1.4](https://github.com/HiK87409/SuNote-Releases/releases/tag/v0.1.4)** · 2026-08-15

客户端自动更新读取：

```text
https://github.com/HiK87409/SuNote-Releases/releases/latest/download/sunote-update.json
```

### 主程序

| 平台 | 文件 |
| --- | --- |
| macOS Apple Silicon | [Sunote-0.1.4-macos-arm64.zip](https://github.com/HiK87409/SuNote-Releases/releases/download/v0.1.4/Sunote-0.1.4-macos-arm64.zip) |
| macOS Intel | [Sunote-0.1.4-macos-x64.zip](https://github.com/HiK87409/SuNote-Releases/releases/download/v0.1.4/Sunote-0.1.4-macos-x64.zip) |
| Windows x64 便携版 | [Sunote-0.1.4-windows-x64-portable.zip](https://github.com/HiK87409/SuNote-Releases/releases/download/v0.1.4/Sunote-0.1.4-windows-x64-portable.zip) |

### 语音模型（可选，全平台通用）

| 文件 | 用途 |
| --- | --- |
| [sherpa-onnx-models.zip](https://github.com/HiK87409/SuNote-Releases/releases/download/v0.1.3/sherpa-onnx-models.zip) | SenseVoice 识别 + Melo TTS |
| [sherpa-tts-kokoro.zip](https://github.com/HiK87409/SuNote-Releases/releases/download/v0.1.3/sherpa-tts-kokoro.zip) | Kokoro 多音色 TTS |

导入路径：SuNote → 设置 → 语音与模型 → 导入 ZIP（不要手动解压）。

## macOS 打开提示

若提示“身份不明开发者”，将 `Sunote.app` 移入“应用程序”后执行：

```bash
sudo xattr -rd com.apple.quarantine /Applications/Sunote.app
```

## 校验

每个主程序 / 模型 ZIP 旁提供同名 `.sha256` 文件，可用系统工具核对：

```bash
# macOS / Linux
shasum -a 256 -c Sunote-0.1.4-macos-arm64.zip.sha256
```

```powershell
# Windows
Get-FileHash .\Sunote-0.1.4-windows-x64-portable.zip -Algorithm SHA256
```
