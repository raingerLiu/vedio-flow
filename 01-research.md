# 01｜研究与来源

> 状态：v0.1.0 · 2026-12-07 公开资料快照。[返回项目入口](README.md)

## 先看证据层级

本文区分**同行评议**、**预印本**、**项目文档**和**创作者案例**。同行评议也不意味着结论可以推广到所有场景：学习研究回答「观众怎么学」，工程论文回答「流程能生成或修复什么」，项目文档回答「作者说支持什么」。本项目**未实测**中文发音、渲染质量、学习效果或软件兼容性，不引用项目方成绩作为本项目基线。

## 学习设计：可直接借用的原则

| 一手来源 | 发现与应用 |
|---|---|
| [Noetel 等，2022，Multimedia Design for Learning](https://eric.ed.gov/?id=EJ1338120) · 同行评议，综述的综述 | 综述汇总 29 项综述、涉及 1,189 项研究。结合本项目，优先做信号提示、时空相邻和分段；去掉与教学目标无关的装饰。不能用它证明某个渲染器或动画必然更好。 |
| [Brame，2016，Effective Educational Videos](https://pubmed.ncbi.nlm.nih.gov/27789532/) · 同行评议综述 | 从认知负荷、观看参与和主动学习设计视频：给观众一个预测或解释任务；只保留回答该任务所需的内容。播放完成率不是理解成绩。 |
| [Muller，Designing Effective Multimedia for Physics Education](https://www.per-central.org/items/detail.cfm?ID=11344) · 学位研究 | 可借用「先暴露误解，再用证据纠正」的讲法。效果取决于受众、已有知识和主题，不能把物理教育结论当成所有科普的保证。 |

## 自动化研究：借方法，不照搬成绩

| 一手来源 | 可复用机制 | 证据边界 |
|---|---|---|
| [Code2Video，ICML 2026](https://proceedings.mlr.press/v306/chen26bx.html) · [代码](https://github.com/showlab/Code2Video) | 先规划知识顺序和镜头，再生成和修复代码，最后审视觉效果。TeachQuiz 的思路可以转化为真人迁移题。 | TeachQuiz 让视觉模型看视频答题；它不是人类学习效果，也不是 DeepSeek 对照。 |
| [EcoVid，2026-11-30，预印本](https://arxiv.org/html/2611.40472v1) · [MIT 代码](https://github.com/yuriYanZeXuan/EcoVid) | 用 `[[s1]]` 等句子锚点绑定实测语音边界，以 8 Hz 几何采样查布局；Bench60 含 30 个中文与 30 个英文主题，覆盖 HyperFrames、Remotion 和 Manim。 | 作者在其设置中报告最高减少 84% 令牌、降低 57% API 成本，以及 2.8% 的静态帧排版缺陷率；不是跨引擎通用排名、DeepSeek 对照或真人学习结果。 |
| [TheoremExplainAgent，ACL 2025](https://aclanthology.org/2025.acl-long.332/) · 同行评议 | 长程定理讲解先规划依赖，再产出 Manim 场景。 | 定理并非通用技术讲解；生成错误、版式问题和自动评估均需人工把关。 |
| [ManimAgent，EMNLP 2026](https://aclanthology.org/2026.emnlp-main.2542/) · [公开仓库](https://github.com/jwj1342/Paper2Manim) | 记录成功镜头和验证过的失败修法供下一期复用。 | 公开可读不等于允许集成和再发布；仓库许可未确认。 |
| [Paper2Video，arXiv 版本](https://arxiv.org/abs/2510.05096) · [PaperTalker 代码](https://github.com/showlab/Paper2Video) | 把讲解定位到幻灯片上的对象，借鉴字幕、光标和语音的配合。 | 基准面向论文展示，不能据此证明适合所有中文工程科普。 |

## 学创作者的方法，不照搬素材

- [3Blue1Brown：Attention](https://www.3blue1brown.com/lessons/attention/)：先用同一词在不同语境中的歧义建立问题，再逐步把抽象机制落回同一画面。借用连续的视觉指代；[场景代码仓库](https://github.com/3b1b/videos)的许可是 CC BY-NC-SA 4.0，并非 Manim 引擎的 MIT。
- [Veritasium：The Biggest Myth in Education](https://www.veritasium.com/videos/2021/7/9/the-biggest-myth-in-education)：用具体问题检验观众直觉；揭晓后要求说出原因，不把「惊讶」当理解。
- [Kurzgesagt：制作流程](https://kurzgesagt.org/what-we-do?visit=videos)：借鉴阅读一手资料、请专家复核、公开来源表；不必复制高成本插画流程。
- [李宏毅生成式 AI 导论](https://speech.ee.ntu.edu.tw/~hylee/genai/2024-spring.php)：学中文课程的前置概念安排；[Karpathy：Zero to Hero](https://github.com/karpathy/nn-zero-to-hero)：学如何用最小例子和练习让结论可验证。

技术主题的主张来源单独放在每期证据表；首片起点是 [Williams 等，Roofline，2009](https://doi.org/10.1145/1498765.1498785)。使用范围与假设见[首片验证](04-pilot.md)。

## 变更记录

- 2026-12-07 · v0.1.0 · Added：整理研究和创作者来源，并记录适用边界。
