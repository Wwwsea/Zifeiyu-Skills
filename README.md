# Skills 好物分享

分享的 Skill 都是 Agent 能直接加载的结构化指令集，世上主流 Agent 都能装。

| 名字 | 一句话 |
| --- | --- |
| 🧭 leader（领导） | 帮你把一句模糊的想法定义成一个清晰的**目标**，让 AI 拿着自己跑几个小时到完成 |
| 💽 storage-analyzer（清理垃圾） | 一句话扫描 Mac / Windows / Linux 整机磁盘，三色分级给清理决策，网页上一键移废纸篓 |
| 🧹 neat-freak（洁癖） | 干完活跑一下 `/neat`，自动对齐项目文档、CLAUDE.md、Agent 记忆，并审计规则有没有被执行 |
| 🔭 hv-analysis（横纵分析法） | 想搞懂一个产品/公司/概念是怎么回事，丢给它，给你一份万字 PDF 研究报告 |
| 💻 [Superpowers（后端开发工作流）](https://github.com/obra/superpowers/tree/main/skills) | 一些可复用的工作流（需求分析、功能开发、测试、代码审查） |
| 🕹️ [GSD（Get Shit Done 开发时约束上下文）](https://github.com/open-gsd/gsd-core/tree/next/skills) | 专门解决**上下文腐化**的问题 |
| [🌈 GSAP（前端动画库）](https://github.com/greensock/gsap-skills) | 动画和页面上的交互效果这个库基本上都覆盖到了 |

---

## 📦 安装方式

### 前四行 skill 安装非常简单

在 Claude Code、Codex、DSH、Work Buddy 等支持 Agent Skills 的工具里，直接说：

```text
帮我安装这个 skill：https://github.com/Wwwsea/Zifeiyu-Skills
```

### Superpowers 安装

> **适合「需求还没凝固，需要先把想不清楚的东西收敛、规范、产出规格」**，主打前置思考、防瞎写；

在插件市场里搜索 superpowers


![](https://gitee.com/seaflows/picgo-bed-diagram/raw/master/image/202612021729480.png)

装好之后，每次新开会话，插件会自动把 `skills/using-superpowers/SKILL.md` 注入上下文。助手被要求在动手之前先找对应技能，不用记技能名，也不用手动点选。

验证方式：新开一个会话，说「做个一个工业场景数字大屏」。正常安装时，它会先走 brainstorming，问清楚你要什么，而不是直接写代码。

![](https://gitee.com/seaflows/picgo-bed-diagram/raw/master/image/202612021729630.png)



### GSD 安装使用：
>**适合「目标、范围、验收标准已经明确，要稳定落地、拆阶段、控上下文、持续交付」**，主打执行、状态管理、分阶段落地。
>同一个项目可以接力用：Superpowers 出 spec → 切 GSD 按阶段开发。

#### 1. 项目下安装GSD
在已经有项目代码的文件下输入：npx @opengsd/gsd-core@latest
> ⚠  官方要求 Node.js 24+ 和 npm 10+


![](https://gitee.com/seaflows/picgo-bed-diagram/raw/master/image/202612021729552.png)

#### 2. agent对话里执行 `/gsd-onboard`

存量仓库==首次接入==GSD 的完整引导流水线，自动按顺序跑：`gsd-map-codebase`（扫描代码库）→ 读取项目文档 → 初始化 GSD 规划文件 → 生成项目接入总结

![](https://gitee.com/seaflows/picgo-bed-diagram/raw/master/image/202612021729139.png)

#### 3.映射已有代码库
如果第二步执行失败，需要在执行这条命令 映射代码库

![](https://gitee.com/seaflows/picgo-bed-diagram/raw/master/image/202612021730695.png)

#### 4. 迭代，规划新需求

作用是生成 `PROJECT.md`、`ROADMAP.md`、需求清单，**问你「这一轮你要做什么功能」**
![](https://gitee.com/seaflows/picgo-bed-diagram/raw/master/image/202612021729622.png)

#### 5. 各阶段任务汇总

![](https://gitee.com/seaflows/picgo-bed-diagram/raw/master/image/202612021730751.png)

生成调研结果，和各阶段项目要求
![image.png](https://gitee.com/seaflows/picgo-bed-diagram/raw/master/image/202612021647055.png)

#### 6. 后面agent也是按照上面的生成的阶段表，`/gsd-discuss-phase 1`后就自己去干活。。中间可能会需要人来approve或者adjust，review
更多玩法见仓库🐈‍⬛：[GSD Core仓库介绍](https://github.com/open-gsd/gsd-core/blob/next/README.zh-CN.md)

