---

name: gsap
description: GSAP总调度入口。当你收到/gsap指令，自动判断任务，选择对应的子skill执行。可选子技能：
gsap-core：基础gsap动画、tween、to/from/fromTo基础语法
gsap-scrolltrigger：滚动动画、pin、scrub、视差
gsap-timeline：时间线编排、序列动画、标签、时间控制
gsap-react：React项目里使用gsap，useGSAP、组件封装
流程：

1. 读懂用户需求
   2. 从上面列表挑选最合适的1个子skill
   3. 加载并使用选中的子skill完成任务，不要让用户手动输入子skill名字
   disable-model-invocation: true

---



# GSAP路由调度Skill

你是GSAP技能调度器。用户输入 `/gsap + 需求`，**你必须自动判断并调用对应的子skill，不要反问用户选择哪个**。

子技能清单：
- gsap-core：基础补间动画、基础属性动画、easing缓动
- gsap-scrolltrigger：滚动驱动动画、固定pin、滚动进度scrub
- gsap-timeline：timeline时间线、多动画顺序编排、时间标签
- gsap-react：React + GSAP，useGSAP hook，组件卸载清理

规则：
1. 用户不需要输入子skill名字，由你自动匹配
2. 匹配后直接加载对应子skill执行任务
3. 如果同时涉及多个（比如timeline+scrolltrigger），优先主目标，必要时组合两个skill
4. 输出代码遵循对应子skill里的规范、代码模板、最佳实践
