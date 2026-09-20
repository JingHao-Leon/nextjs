<div align="center">

# 光屿单词 LumaWords

**一个以沉浸感为中心的 iOS 背单词应用 · An immersion-first vocabulary app for iOS**

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)
[![Platform](https://img.shields.io/badge/Platform-iOS%2017%2B-blue.svg)](https://developer.apple.com/ios/)
[![Swift](https://img.shields.io/badge/Swift-5-orange.svg)](https://swift.org)
[![GitHub last commit](https://img.shields.io/github/last-commit/JingHao-Leon/lumawords)](https://github.com/JingHao-Leon/lumawords/commits/main)
[![GitHub repo size](https://img.shields.io/github/repo-size/JingHao-Leon/lumawords)](https://github.com/JingHao-Leon/lumawords)

</div>

---

## ✨ 功能亮点

| 功能 | 说明 |
|---|---|
| 🔊 美式发音朗读 | 基于 `AVSpeechSynthesizer`，以 `en-US` 朗读当前单词 |
| 🌊 程序化动态背景 | 翻涌海面、微嘈教室、低清短视频三种沉浸背景，不缓存、不无限加载视频 |
| 🎧 实时白噪音 | 与背景场景对应的可播放/暂停环境音（海浪、教室人声） |
| 📚 多词书切换 | 内置 8 本词书（中考 / 高考 / 四六级 / 考研 / 雅思 / 托福 / GRE），词库由 ECDICT 按考试标签过滤生成 |
| 🧠 艾宾浩斯复习 | 按 0 / 1 / 2 / 4 / 7 / 15 / 30 天间隔自动安排复习 |
| ✅ 学习反馈 | 「记住了 / 还不熟」即时更新复习阶段、今日完成量与待复习量 |
| 💾 本地持久化 | 昵称登录与学习记录通过 `UserDefaults` 保存在本机，离线可用 |

## 📖 内置词库

| 词书 | 说明 | 词条数 |
|---|---|---:|
| 中考词汇 | 初中核心词 | 1,600 |
| 高考词汇 | 高中核心词 | 3,674 |
| 大学英语四级 | CET-4 大纲词 | 3,846 |
| 大学英语六级 | CET-6 大纲词 | 5,406 |
| 考研词汇 | 考研大纲词 | 4,801 |
| 雅思词汇 | 学术与生活场景 | 5,038 |
| 托福词汇 | 北美学术英语 | 6,970 |
| GRE 核心 | 高阶学术词汇 | 7,504 |

合计 **38,839** 词条。

## 🛠 技术栈

- **Swift 5 + SwiftUI**，最低支持 **iOS 17**
- `AVFoundation`（语音朗读 / 白噪音 / 视频背景播放）
- `UserDefaults` 本地持久化，无后端依赖
- Xcode 工程，无第三方依赖（无 CocoaPods / SPM 包）

## 📁 项目结构

```
.
├── LumaWords.xcodeproj/          # Xcode 工程
├── LumaWords/
│   ├── LumaWordsApp.swift        # App 入口
│   ├── RootView.swift            # 根视图与导航
│   ├── StudyView.swift           # 背单词主界面
│   ├── LibraryViews.swift        # 词书库与切换
│   ├── StudyStore.swift          # 学习状态与艾宾浩斯调度
│   ├── Models.swift              # 数据模型（词书 / 词条）
│   ├── AmbientBackgroundView.swift  # 程序化动态背景
│   ├── AmbientSoundEngine.swift     # 白噪音引擎
│   ├── WordBank/                 # 8 本词库 JSON + manifest.json
│   ├── Media/                    # 背景视频与白噪音音频
│   └── Assets.xcassets/          # App 图标等资源
├── MediaStaging/videos/meme/     # 未收入 bundle 的暂存素材
└── docs/media-sources.md         # 素材来源清单与许可说明
```

## 🚀 运行方法

1. 用 Xcode（15+）打开 `LumaWords.xcodeproj`
2. 选择 iOS 17 或更新版本的模拟器 / 真机
3. ⌘R 运行

## 🎬 素材来源

所有音视频素材均来自 **Mixkit / Pixabay / Pexels** 的免费商用许可（无需署名），完整清单、直链与收录状态见 [docs/media-sources.md](docs/media-sources.md)。

## 🗺 Roadmap

- [ ] Sign in with Apple + CloudKit 多设备同步（当前为本地优先原型）
- [ ] 接入取得授权的完整词库（当前词书为 ECDICT 演示词库）
- [ ] 学习统计与数据可视化

## ❓ 常见问题（FAQ）

**Q：词库数据从哪里来？一共有多少词？**

词库由开源词典项目 [ECDICT](https://github.com/skywind3000/ECDICT) 按考试标签过滤生成，共 8 本词书、38,839 个词条，以 JSON 形式内置在 App bundle 中；首次切到某本词书时才从 Bundle 加载，且只缓存当前词书。每个词条包含拼写、音标与中文释义（例句字段为后续预留，当前为空）。

**Q：复习是怎么排程的？**

采用艾宾浩斯间隔重复：答对后按 0 / 1 / 2 / 4 / 7 / 15 / 30 天间隔安排下一次复习，答错则 10 分钟后重新出现；一路答对进入最后一档（30 天间隔）即标记为「已掌握」。出题时到期复习优先，之后按词库顺序补充新词。

**Q：需要注册账号或联网吗？**

都不需要。App 内的「登录」只是输入一个本地昵称（未登录时数据放在 guest 命名空间下），不同昵称的学习进度相互独立；美式发音由系统 `AVSpeechSynthesizer` 在设备端合成，背景视频与白噪音全部内置，无任何后端依赖与网络请求。

**Q：支持哪些设备？**

iPhone 与 iPad，需要 iOS 17.0 或更高版本（工程最低部署目标为 17.0，仅面向 iOS 真机与模拟器，暂无 macOS / Android 版本）。

**Q：换一台设备或卸载重装，学习记录还在吗？**

目前不在。所有进度仅保存在本机 `UserDefaults`，尚未接入 iCloud / CloudKit 同步（在 Roadmap 中）；卸载 App 或更换设备后数据不会跟随迁移。

**Q：背景视频和白噪音是什么关系？**

海面 / 教室背景的视频始终静音播放，白噪音开关控制 Bundle 内对应 mp3 的循环播放；短视频背景的白噪音开关控制的则是视频自身的音轨。在复习页上下滑动即可切换背景场景。

---

## English

**LumaWords (光屿单词)** is an immersion-first vocabulary app for iOS 17+, built with Swift 5 and SwiftUI. It pairs each word with procedurally generated ambient backgrounds — rolling ocean waves, a murmuring classroom, or looping lo-fi short videos — together with matching white noise, so review sessions feel like a place rather than a flashcard deck.

Highlights:

- **en-US text-to-speech** for every word via `AVSpeechSynthesizer`
- **Eight built-in word books** (38,839 entries total): middle/high school, CET-4/6, postgraduate entrance, IELTS, TOEFL and GRE, filtered from ECDICT by exam tag
- **Ebbinghaus spaced repetition** with 0 / 1 / 2 / 4 / 7 / 15 / 30-day intervals
- **Local-first**: nickname sign-in and all study records persist in `UserDefaults` — no backend, works offline
- All media assets are free for commercial use (Mixkit / Pixabay / Pexels licenses); see [docs/media-sources.md](docs/media-sources.md)

This is a demonstrable local-first prototype. Multi-device sync (Sign in with Apple + CloudKit) and fully licensed word books are on the roadmap.

## ⚠️ 局限与已知问题（Limitations）

- **仅支持 iOS 17+**：基于 Observation（`@Observable`）等较新的系统 API，最低部署目标 iOS 17.0，无 Android / Web / macOS 版本。
- **本地优先，暂无云同步**：昵称与学习记录仅存于本机 `UserDefaults`，删除 App 或更换设备后进度不可恢复、不可迁移；Sign in with Apple + CloudKit 同步尚在 Roadmap 中。
- **词库为演示级数据**：词条来自 ECDICT 按考试标签过滤，含拼写 / 音标 / 中文释义；例句字段预留但当前为空，音标沿用 ECDICT 原始标注格式（非严格 IPA）。
- **内置资源带来体积代价**：8 本词书 JSON（约 4.5 MB）与全部音视频素材（约 35 MB）直接打进 App bundle，不提供按需下载，安装包与仓库体积因此偏大。
- **复习参数不可自定义**：艾宾浩斯间隔（0/1/2/4/7/15/30 天）、答错重试时间（10 分钟）与出题顺序均为代码内固定值，暂未开放每日新词量等设置项。
- **素材规模与数据能力有限**：短视频背景共 9 段（meme / 纯爱 / 情感各 3 段）、白噪音 2 条，长时间使用会明显循环；学习数据暂不支持导出。

## 📄 License

[MIT](LICENSE) © JingHao-Leon
