---
slug: pstack-pi
displayName: pstack for pi
version: 1.0.0
summary: pstack 严谨工程工作流的 pi 原生移植：poteto-mode 入口、22 个 playbook、24 条原则叶子，加委派、比稿、对抗评审与决策轨迹。
license: MIT
---

# pstack for pi

这是发布清单。pi 加载的不是本文件，而是 `skills/` 下每个含 `SKILL.md` 的目录。

移植自 pstack 0.15.51（作者 Lauren Tan / poteto），把原本绑定 Cursor 的机制换成 pi 的等价物，并把正文改写为中文。装法、机制对照和取舍记录见 `README.md`。

一句话保留的原始意图：想快，就先钻得深。少写，但写高质量的东西。

## 入口

`/skill:poteto-mode` 后面接你的任务。它读你的要求，从 22 个 playbook 里挑一个，并在各步骤需要时调用其他 skill。

其余 skill 都是情景性的：

- 委派与评审：**architect**、**arena**、**swarm**、**interrogate**、**no-comments**、**blast-radius**
- 表达：**unslop**、**no-prose**、**technical-writing**、**bro**、**in-your-own-words**、**sharpen**、**reframe**、**teach**、**how**、**why**、**correct**
- 纪律：**tdd**、**benchmark-checklist**、**show-me-your-work**、**figure-it-out**、**reflect**、**typescript-best-practices**
- 原则叶子：24 个 `principle-*`，只被 poteto-mode 引用，由它按需读取
