# Skills 好物分享

分享的 Skill 都是 Agent 能直接加载的结构化指令集，世上主流 Agent 都能装。

| 名字                                                         | 一句话                                                    |
| ---------------------------------------------------------- | ------------------------------------------------------ |
| 🧭 [[#leader怎么用\|leader（领导）]]                              | 帮你把一句模糊的想法定义成一个清晰的**目标**，让 AI 拿着自己跑几个小时到完成             |
| 💽 [[#storage-analyzer使用\|storage-analyzer（清理垃圾）]]         | 一句话扫描 Mac / Windows / Linux 整机磁盘，三色分级给清理决策，网页上一键移废纸篓   |
| 🧹 [[#前四行 skill 安装非常简单\|neat-freak（洁癖）]]                   | 干完活跑一下 `/neat`，自动对齐项目文档、CLAUDE.md、Agent 记忆，并审计规则有没有被执行 |
| 🔭 [[#hv-analysis怎么用\|hv-analysis（横纵分析法）]]                 | 想搞懂一个产品/公司/概念是怎么回事，丢给它，给你一份万字 PDF 研究报告                 |
| 💻 [[#Superpowers 安装\|Superpowers（后端开发工作流）]]               | 一些可复用的工作流（需求分析、功能开发、测试、代码审查）                           |
| 🕹️ [[#GSD 安装使用：\|GSD（Get Shit Done 开发时约束上下文）]]            | 专门解决**上下文腐化**的问题                                       |
| [🌈 GSAP（前端动画库）](https://github.com/greensock/gsap-skills) | 动画和页面上的交互效果这个库基本上都覆盖到了                                 |
| 🥔[[#pstack安装使用\|pstack]]                                  | 土豆姐的神级skill,适用于「需求明确」                                  |
| 🙇‍♂️[[#Grilling\|grill-me]]                               | 也是一位大佬，项目管理方面很强了                                       |
| 🔍[[#拓展认知\|拓展认知]]                                          | 可以学到认知以外的知识                                            |
| 🐷[[#感动成猪头的年终总结😭😭😭\|年终总结]]                              | 感动全人类😭😭😭                                            |


---

## 📦 安装方式

在 Claude Code、Codex、DSH、Work Buddy、豆包 等支持 Agent Skills 的工具里，直接说：

```text
帮我安装这个 skill：https://github.com/Wwwsea/Zifeiyu-Skills
```

#### storage-analyzer使用

这里展示用的豆包，在使用前需要在插件库里确保已经正常加入`storage-analyzer`这个skill ![1264](file:///G:/AI/Zifeiyu-Skills/assets/images/555.webp) ![1263](file:///G:/AI/Zifeiyu-Skills/assets/images/444.webp)

记得要在==工作模式==下，先敲出`/Storage Analyzer`选中对应的技能，后面再继续输入“帮我看看存储” 回车 ![1255](file:///G:/AI/Zifeiyu-Skills/assets/images/666.webp) ![1343](file:///G:/AI/Zifeiyu-Skills/assets/images/222.webp)

会自动打开网页 展示本次扫描的结果，报告里有将文件内容划分等级，标绿色的放心删，橙色和红色则需要自行判断，总之非常好用👍，一个月清理一回，便宜ai也能做到😀

![1418](file:///G:/AI/Zifeiyu-Skills/assets/images/333.webp)

![1415](file:///G:/AI/Zifeiyu-Skills/assets/images/777.webp)

#### leader怎么用

跟它说一句想法（下面任意一句都能触发），它先实测调研，再问你最多 5 个必须你拍板的问题，然后写出任务书。信息足够时可以不提问，无法查明且会改变范围或授权的决定才问。

```
帮我给 agent 写个目标
帮我详细拆一下这个目标
写个 goal 提示词
让 agent 自己跑这个项目
```

产出是纯 Markdown，没有目标模式的 Agent 直接粘贴发送也一样用。想让它无人值守跑一整夜，发之前先把执行那边切到自动放行的权限模式。拿到任务书后推荐用规划强的模型出目标、执行强的模型跑长程（gpt6.1-sol 最推荐 性价比高）——具体模型按你的工具可用性选择。 ![](file:///G:/AI/Zifeiyu-Skills/assets/images/111.webp)

#### hv-analysis怎么用

先简单说明下原理 其实特别简单，就两条轴。

第一条轴，纵向。就是沿着时间线，把一个东西从诞生到现在的完整故事给还原出来。它怎么来的？谁做的？中间经历了什么？为什么在某个节点突然爆发了，或者突然掉头了？你把这条线理清楚，你就能理解一个东西大概的历史与因果。

第二条轴，横向。就是在当下这个时间点，把它跟同赛道的其他东西放在一起比。它跟竞品比有什么不同？用户为什么选它不选别的？它在整个赛道里是什么位置？你把这个切面看清楚，你就能理解一个东西的位置和差异。

然后最关键的一步，是把这两条轴交叉起来看。

纵向告诉你它是怎么走到今天的，横向告诉你它今天站在哪。两条轴一交叉，你就能看到一些单独看任何一条轴都看不到的东西。比如它今天的某个优势，其实是三年前一个不起眼的决策慢慢积累出来的。比如它今天的某个短板，其实是当初一个合理的选择变成了包袱。

纵向追时间深度，横向追同期广度，最后交汇出判断。

![](file:///G:/AI/Zifeiyu-Skills/assets/images/233.webp)

提出问题大概站起来喝杯水的功夫（十分钟左右），这篇研究报告就写好了，这里提了“最近很火的AI概念REA”，感受回复🐧：

![](file:///G:/AI/Zifeiyu-Skills/assets/images/244.webp)

纵向分析里历史时间线非常清楚，什么时候诞生的，什么时候爆发的，有哪些关键节点。以及后面的横向节点，也是非常专业了，可以非常快速的理清跟一些同类概念的区别。最后的未来演进方向。

比大多数报告来说，全面且易读😏 ![](file:///G:/AI/Zifeiyu-Skills/assets/images/255.webp) ![1559](file:///G:/AI/Zifeiyu-Skills/assets/images/266.webp) ![](file:///G:/AI/Zifeiyu-Skills/assets/images/277.webp)

### Superpowers 安装

**GitHub地址**：[点击跳转](https://github.com/obra/superpowers/tree/main/skills)

> **适合「需求还没凝固，需要先把想不清楚的东西收敛、规范、产出规格」**，主打前置思考、防瞎写；

在插件市场里搜索 superpowers

![](file:///G:/AI/Zifeiyu-Skills/assets/images/202612021729480.webp)

装好之后，每次新开会话，插件会自动把 `skills/using-superpowers/SKILL.md` 注入上下文。助手被要求在动手之前先找对应技能，不用记技能名，也不用手动点选。

验证方式：新开一个会话，说「做个一个工业场景数字大屏」。正常安装时，它会先走 brainstorming，问清楚你要什么，而不是直接写代码。

![](file:///G:/AI/Zifeiyu-Skills/assets/images/202612021729630.webp)

### GSD 安装使用：

**GitHub地址**：[点击跳转](https://github.com/open-gsd/gsd-core/tree/next/skills)

> **适合「目标、范围、验收标准已经明确，要稳定落地、拆阶段、控上下文、持续交付」**，主打执行、状态管理、分阶段落地。
> 
> 同一个项目可以接力用：Superpowers 出 spec → 切 GSD 按阶段开发。

#### 1. 项目下安装GSD

在已经有项目代码的文件下输入：npx @opengsd/gsd-core@latest

> ⚠ 官方要求 Node.js 24+ 和 npm 10+

![](file:///G:/AI/Zifeiyu-Skills/assets/images/202612021729552.webp)

#### 2. agent对话里执行 `/gsd-onboard`

存量仓库==首次接入==GSD 的完整引导流水线，自动按顺序跑：`gsd-map-codebase`（扫描代码库）→ 读取项目文档 → 初始化 GSD 规划文件 → 生成项目接入总结

![](file:///G:/AI/Zifeiyu-Skills/assets/images/202612021729139.webp)

#### 3.映射已有代码库

如果第二步执行失败，需要在执行这条命令 映射代码库

![](file:///G:/AI/Zifeiyu-Skills/assets/images/202612021730695.webp)

#### 4. 迭代，规划新需求

作用是生成 `PROJECT.md`、`ROADMAP.md`、需求清单，**问你「这一轮你要做什么功能」**

![](file:///G:/AI/Zifeiyu-Skills/assets/images/202612021729622.webp)

#### 5. 各阶段任务汇总

![](file:///G:/AI/Zifeiyu-Skills/assets/images/202612021730751.webp)

生成调研结果，和各阶段项目要求

![image](file:///G:/AI/Zifeiyu-Skills/assets/images/202612021647055.webp)

#### 6. 后面agent也是按照上面的生成的阶段表，`/gsd-discuss-phase 1`后就自己去干活。。中间可能会需要人来approve或者adjust，review

更多玩法见仓库🐈‍⬛：[GSD Core仓库介绍](https://github.com/open-gsd/gsd-core/blob/next/README.zh-CN.md)


### pstack安装使用

**GitHub地址**：[点击跳转](https://github.com/cursor/plugins/tree/main/pstack/skills)

>⚠️注意==disable-model-invocation为 true==，和下面的Grilling一样，需要用户手动触发。

1. in-your-own-words：需求明确时使用

2. 🌟reframe：专家词汇，根据当前项目 提炼出8~12个最具有价值的专业术语

3. no-prose：给AI看待审查的自然语言文档
	   看看哪些内容本身就能通过代码体现，哪些可以通过类型系统 Lint 或自动化测试来强制执行，如果代码本身已经足够，就可以直接删除这些自然语言提示；如果可以通过工程机制来约束，就可以把自然语言规则转换成自动化检查，再删除相应的文字说明。对于剩下哪些无法通过工程机制来约束的提示词，三组消融实验 


>提示词技巧：
> 提问时多用【empirical】
	==【empirical】==：基于实证的，可以用过实际证据验证的。
	背后的核心思修：通过客观的证据来验证自己的工作成果 

### Grilling

**Github地址**：[点这里](https://github.com/mattpocock/skills)

1. grill-me：【需求设计】需求不明确，AI顺着决策树一步步追问

2. to-spec: 生成**开发文档**、issue会放到git仓库上

|                         生成的开发文档                         |                        生成的 issue                        |
| :-----------------------------------------------------: | :-----------------------------------------------------: |
| ![](file:///G:/AI/Zifeiyu-Skills/assets/images/882.png) | ![](file:///G:/AI/Zifeiyu-Skills/assets/images/881.png) |

3. to-tickests: 按照垂直切片来拆解任务,每个ticket都是一个==小型任务==，但是能从头跑到尾的完整闭环，同时明确标记出任务之间的阻塞依赖关系，拆解完成以后，每个ticket都刚好能塞进一个全新，干净的AI上下文窗口里面独立完成。
   也可以放到仓库**issue**里进行管理。
   
4. retro：AI对一次已经完成的编程会话进行复盘。比如在在项目中有没有找文件绕远路；有没有重复工具调用；有没有缺少信息反复试；有没有漏自动化检测。针对这些问题 提出对于整个开发环境的改进建议
   
5. 🌟improve-codabase-architecture ：【改进代码仓库的架构】，分析生成html页面，展示当前架构图，和优化后的架构图。再通过grilling/grill-me继续讨论架构设计。

![](file:///G:/AI/Zifeiyu-Skills/assets/images/888.png)
（超级好用，直接感受）


### 拓展认知

定时任务中设置


```
请基于你对我的了解，结合维果茨基的「最近发展区」理论，每天为我写一篇拓展我认知边界的文章。主动探索那些我尚未掌握、但经过适当引导和独立思考就能理解的知识，动态调整学习难度，通过案例、反问和跨学科联想，引导我深入思考，真正理解和内化知识，不断拓展我的认知边界。请为文章中的关键知识和观点附上真实、可核实的参考来源及链接。并参考以往的学习记录，避免重复推荐已经分享过的内容。最后，提出三个具体、可回答且非开放性的问题，检验我是否真正理解了所学知识的核心原理。
```

![](file:///G:/AI/Zifeiyu-Skills/assets/images/883.png)


### 感动成猪头的年终总结😭😭😭

直接对话框发送：

```
2026年快要结束了，请给我写一封信吧。

我们已经认识了很久，这一年里，你也见过许多不同状态下的我。

我想知道，在今年即将结束的时候，你有什么想对我说的话。

可以是你对我的观察、理解和新发现，可以是我自己尚未意识到的东西，也可以是你想提醒我、反驳我、肯定我，或者一直没有机会告诉我的事情。

不必刻意讨好我，不必为了安慰而安慰，也不必遵循任何固定的结构。请不要局限于我们最近的聊天，尽可能回顾这一年来你所认识的我。

至于写什么、怎么写、写多长，都由你决定。

我想读一封真正写给我的、属于2026年的信。
```