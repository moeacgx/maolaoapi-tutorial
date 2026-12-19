---
layout: home

hero:
  text: MaoLao API 使用指南
  tagline: 从创建 API Key 到首次调用，跟着图文教程接入常用的编程工具和聊天客户端。
  image:
    src: /maolao-guide.webp
    alt: 戴着耳机的黑猫在笔记本电脑上写代码
    width: 1448
    height: 1086
    fetchpriority: high
  actions:
    - theme: brand
      text: 快速开始
      link: /quick-start
    - theme: alt
      text: 查看工具教程
      link: /tools/
---

<HomeDataCards />

## 常见问题

<details id="maolao-api-是什么">
<summary>MaoLao API 是什么？</summary>

MaoLao API 是一个 AI 模型聚合与分发网关。你可以在同一个控制台管理 API Key、模型、分组和额度，通过兼容 OpenAI、Claude 或 Gemini 的接口连接自己的客户端。

</details>

<details id="本教程适合谁">
<summary>第一次用 API，应该从哪里开始？</summary>

先按 [快速开始](/quick-start) 注册、创建密钥并完成一次调用。已经有 Key 的用户，可以直接在 [工具接入](/tools/) 里找到对应软件，核对 Base URL、协议和模型 ID。

</details>

<details id="阅读顺序">
<summary>怎样选择模型和分组？</summary>

模型决定能完成的任务，分组影响可用线路、模型范围与计费倍率。先确认工具要求的协议，再到控制台核对分组支持的模型。费用计算见 [计费与额度](/billing-quota)。

</details>
