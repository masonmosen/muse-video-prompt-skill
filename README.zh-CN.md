# Muse Video Prompt Skill

[English](README.md) | [简体中文](README.zh-CN.md)

**一套为 Muse 内置视频生成（Muse Video）打磨的实战工作流 skill：从提示词到成片。**

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE) [![GitHub stars](https://img.shields.io/github/stars/masonmosen/muse-video-prompt-skill.svg)](https://github.com/masonmosen/muse-video-prompt-skill/stargazers)

**Muse Video 2：单条最长 30 秒——前提是提示词里写明时长。这个 skill 教你把 30 秒写满、写稳的提示词结构。**

## v2.0.0 更新

- Muse Video 2 把单条上限从 10 秒提到 30 秒。关键坑：提示词必须写明目标时长，不写默认 10 秒、节拍会被压缩。
- 提示词模板更新：节拍时间轴按写明的全长展开。
- 分段拼接只用于超过 30 秒的片子。
- 新增 ffprobe 时长验证——提示词写了 20 秒，不等于成片是 20 秒。
- 可用性说明更新：403 是地区/账号可用性问题，`model_overloaded` 是上游繁忙的暂时状态，两者处理方式不同。
- 诚实线不变：内置视频不承诺锁脸。

## 案例

案例库摘录（见 `references/cases/`）：

- **20 秒单条生成（2026-12-25 实测）**——提示词写明时长时，单条生成完整保持 20.000 秒时间轴；不写时长则默认 10 秒。
- **杭州国庆游 30.04 秒 9:16**——整链案例：提示词 → 多段拼接 → 抽帧验证。
- **麻将 30 秒**——反面案例，保留为边界记录：snapshot 不锁脸，三段用了不同的人。

## 效果图

生成的示例静帧，展示本技能覆盖的四种典型风格——电影剧照、产品广告、动画、手机直拍真实感：

| 电影剧照风 · 雨夜东京 | 产品广告风 · 机械腕表 |
|---|---|
| ![电影剧照风雨夜东京](assets/gallery/cinematic-rainy-tokyo.jpg) | ![产品广告风机械腕表](assets/gallery/product-watch-ad.jpg) |
| **动画风 · 海边坡道** | **手机直拍真实感 · 上海早餐摊** |
| ![动画风海边坡道](assets/gallery/anime-seaside-slope.jpg) | ![手机直拍上海早餐摊](assets/gallery/phone-shot-breakfast-stall.jpg) |

## 安装

```bash
git clone https://github.com/masonmosen/muse-video-prompt-skill.git
# 放进你的 agent 的 skills 目录，例如：
#   Claude Code → ~/.claude/skills/muse-video-prompt-skill/
```

## 安全说明

本 skill 只带一个 30 行的小脚本 `bin/extract_frames.py`：只调本地 `ffprobe`（读视频时长）和 `ffmpeg`（抽帧存 PNG）。不联网、不下载、不读任何账号密码，除了你指定的 PNG 不写任何文件。如果你的 agent 在安装或运行它之前问你要确认，那是它对第三方代码的常规安全检查，可以放心同意。不想跑脚本也没关系：六段式模板和 `references/` 里的手工抽帧检查完全不需要脚本。

---

做 AI 短视频最难的不是点「生成」，而是**提示词写得准、长片拼得连贯、人物不崩**。
这个 skill 是一套为 Muse 内置视频打磨的实战工作流：

- **六段式提示词模板**：时长画幅 / 人物 / 场景 / 节拍时间轴 / 镜头语言 / 声音 / 对白 / 限制清单，另有 POV 生活流、口播、多段长片三个变体
- **30 秒单条生成**：写明时长、节拍按全长展开；超过 30 秒才拆段，用 snapshot 接续保连贯，ffmpeg 无损拼接
- **抽帧验证**：每段自动抽帧自查，哪些吃进提示词、哪些偏了，白纸黑字写清楚
- **诚实线**：内置视频锁脸弱、参考图不一定像——动手前先说边界，不拿话术包装
- **案例库**：每个实验沉淀一张案例卡（提示词要点 / 结果 / 偏差 / 教训），随用随长

### 和 `muse-video-skill` 的区别

[LuoJiangYong/muse-video-skill](https://github.com/LuoJiangYong/muse-video-skill)（MIT）是优秀的**前期策划引擎**（剧本/分镜/美术 → 编译成下游模型指令），它的工程化思想（thin center + 按需加载 + 确定性脚本）是本 skill 的架构蓝本。
本 skill 定位不同：**内置视频的实战闭环**——写完提示词直接生成、拼接、验证，全流程在一套里跑完，不依赖下游工具。

### 适用与不适用

- ✅ 视频提示词实验、短视频生成、多段拼长片、提示词写法打磨
- ❌ 需要强锁脸的项目 → 走 Seedance / 第三方视频模型（本 skill 会明确告诉你）

## 姊妹技能：Muse Realism Studio

**想要真人手机拍的感觉？** 看姊妹技能 [**Muse Realism Studio（真人写实）**](https://github.com/masonmosen/muse-realism-studio)——校准过的「手机拍」标准、AI 感诊断表、三条真人感路线。本技能管结构，真人感是全部重点时用它。

## License

MIT © 2026 Mason Mosen

---

## 更多 MOSEN 作品

- [ip-picture-workshop](https://github.com/masonmosen/ip-picture-workshop) — 照片 + 文字 → 多页 IP 图文轮播。
- [mason-opc-motion-video](https://github.com/masonmosen/mason-opc-motion-video) — 口播视频 + 文稿 → 可编辑的动态图形视频。
- [mosen-ad-studio](https://github.com/masonmosen/mosen-ad-studio) — 纯代码做的品牌广告与产品宣传片。
- [remake-depth-breakdown](https://github.com/masonmosen/remake-depth-breakdown) — 参考视频 → 深度视频 + Seedance 提示词。
- [cueshot-starter-skills](https://github.com/masonmosen/cueshot-starter-skills) — AI 视频镜头规划与审片的免费入门 skill。
- [reference-video-blueprint](https://github.com/masonmosen/reference-video-blueprint) — 授权参考视频 → 原创 Prompt Contract。
