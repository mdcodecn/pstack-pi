---
name: pstack-pi
description: "pstack 工程工作流合集的索引：poteto-mode 入口、22 个 playbook、24 条原则叶子，加委派、比稿、对抗评审、去 AI 腔与技术写作。用于 /skill:pstack-pi，或需要总览本包有哪些能力、该走哪个 skill 时；真正干活仍从 poteto-mode 起。"
slug: pstack-pi
displayName: pstack for pi
version: 1.0.0
summary: pstack 严谨工程工作流的 pi 原生移植：poteto-mode 入口、22 个 playbook、24 条原则叶子，外加委派、比稿、对抗评审与决策轨迹。
license: MIT
disable-model-invocation: true
---

# pstack for pi

这份文件既是 SkillHub 发布清单，也是本包的能力索引（`/skill:pstack-pi`）。真正干活的入口是 `skills/` 下各个目录，尤其 `/skill:poteto-mode`。

移植自 pstack 0.15.51（作者 Lauren Tan / poteto），把原本绑定 Cursor 的机制换成 pi 的等价物，并把正文改写为中文。装法、机制对照和取舍记录见 `README.md`。

原始意图用一句话概括：想快，就先钻得深；少写，但写高质量的东西。

## 入口

在 `/skill:poteto-mode` 后面写上你的任务。它读你的要求，从 22 个 playbook 里挑一个，并在各步骤需要时调用其他 skill。

其余 skill 都是情景性的：

- 委派与评审：**architect**、**arena**、**swarm**、**interrogate**、**no-comments**、**blast-radius**
- 表达：**unslop**、**no-prose**、**technical-writing**、**bro**、**in-your-own-words**、**sharpen**、**reframe**、**teach**、**how**、**why**、**correct**
- 纪律：**tdd**、**benchmark-checklist**、**show-me-your-work**、**figure-it-out**、**reflect**、**typescript-best-practices**
- 原则叶子：24 个 `principle-*`，只被 poteto-mode 引用，由它按需读取
