# 02｜工具选型

> 状态：v0.1.0 · 2026-12-07 公开文档快照。[返回项目入口](README.md)

## Status

首选组合是**待试片验证的建议**，不是已经部署的技术栈。先用现有幻灯片和自己的录音，之后只对必要镜头试用 HyperFrames。保留讲稿、主张、音频和镜头清单作为可迁移资产，不把它们锁在某个成片工具里。

## Context

优先级从高到低：**证据可追溯与推理可核对 → 观众能迁移理解 → 修改一处代价低 → 制作速度与外观**。在准确性相同的前提下选择更简单的方案。图中关系和数字要求精确，不推荐用自由文本生成的像素视频承载核心框图、数据或公式；可将其留给非证据性的背景镜头。

## Decision

| 层级 | 首选或试验基线 | 什么时候换 |
|---|---|---|
| 资料、讲稿和分镜 | [DeepSeek 官方模型表](https://api-docs.deepseek.com/zh-cn/quick_start/pricing/)在调研时列出 `deepseek-flash`（支持图像理解）和 `deepseek-v4-pro`（纯文本）。Flash 可做提取、起稿、审关键帧；困难推导按需请求 Pro 复核。[Responses API](https://api-docs.deepseek.com/zh-cn/api/create-response/)可约束结构。 | 模型 ID 保持可配置；使用前复核当前视觉、结构化输出及收费。没有对比证明 Pro 在本任务更准。结构校验只查格式，不能替代原文核查。 |
| 快速出片对照 | [Notabit](https://github.com/mahmoud-emad/notabit) · [MIT](https://github.com/mahmoud-emad/notabit/blob/main/LICENSE)；README 列出自托管、DeepSeek 接入、旁白幻灯片和白板。 | 先检查成片主张引用、可编辑场景导出和局部重做；这几项未实测。[NotebookLM Video Overviews](https://support.google.com/notebooklm/answer/16454555)是托管速度对照，不是 DeepSeek 开源方案。 |
| 主渲染 | 现有幻灯片为 A；[HyperFrames](https://hyperframes.heygen.com/introduction)为 B · [Apache-2.0](https://github.com/heygen-com/hyperframes/blob/main/LICENSE)，HTML/CSS/SVG 适合工程图、数据流和逐步高亮；[CLI](https://hyperframes.heygen.com/packages/cli)可辅助查布局。 | 已有稳定 React 模板时才考虑 [Remotion](https://www.remotion.dev/docs/)；它是源码可见，免费资格和公司许可按[官方条款](https://www.remotion.dev/docs/license/faq)。数学和几何变换显著受益时再用 [Manim Community](https://github.com/ManimCommunity/manim)。 |
| 对齐和自动检查 | 先语义段落 + 实测录音时间；[EcoVid](https://github.com/yuriYanZeXuan/EcoVid)可借句子锚点、音频实测时间和几何反馈。 | 逐字高亮才需词级对齐。EcoVid 默认 Edge TTS 依赖在线服务，实际 DeepSeek 兼容性未验证；先借机制，不先引入整套系统。 |
| 语音 | 自己录作第一版；公开内容可试 [DeepSeek TTS](https://api-docs.deepseek.com/zh-cn/guides/tts/)。调研时支持普通话、粤语、英语；未见语速调节参数。 | 本地配音或难词用 [CosyVoice](https://github.com/FunAudioLLM/CosyVoice) 对比 [Qwen3-TTS](https://github.com/QwenLM/Qwen3-TTS)，查权重许可并试听同一段缩写、数字、单位和中英混读。短格式剪辑可参考 [explainer-video](https://github.com/bobobo2026/explainer-video)。 |

## Consequences

- 首片只比较**静态图 vs. 有针对性的动画**；一键成片另记交付时间和修改成本，不混入同一组教学对比。做完一条再讨论增加引擎或整合研究代码。
- 本地渲染、自托管与离线不是同一件事。逐项核对模型、OCR、TTS、字体和日志是否外发；没有明确许可，不把内部材料送给外部服务，也不使用未获授权的声音或素材。
- 后续试用记录工具版本、日期、输入样例、结果与单场景重做时间；不要把论文数据或 README 宣称写成已验收能力。具体流程见[制作工作流](03-workflow.md)，选择停止条件见[首片验证](04-pilot.md)。

## 变更记录

- 2026-12-07 · v0.1.0 · Added：记录分层选型、取舍与验证条件。
