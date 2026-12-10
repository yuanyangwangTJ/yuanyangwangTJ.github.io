---
title: 论文阅读
comments: false
---

<article aria-labelledby="paper-mflashkv" style="margin: 1.5em 0; padding: 1.25em 1.4em; border: 1px solid var(--line-color, #d5d8df); border-radius: 12px;">
  <p style="font-size: .85em; margin: 0 0 .45em;">Xu 等 · 2026 · arXiv:2612.09588v1</p>
  <h2 id="paper-mflashkv" style="margin: 0 0 .45em; border: 0;">MFlashKV</h2>
  <p style="margin: 0 0 .7em;">面向高性能稀疏注意力服务的模型与存储协同设计</p>
  <p style="margin: 0 0 1em;">让模型提前确定要读的 KV 块，把 SSD 读取与推理计算重叠。阅读器提供英文原文、逐段中文翻译和术语释义。</p>
  <p style="margin: 0; display: flex; flex-wrap: wrap; align-items: center; gap: .5em 1em;">
    <a class="btn" href="/papers/mflashkv/">打开中英对照阅读器</a>
    <a href="https://arxiv.org/abs/2612.09588">arXiv 原文</a>
  </p>
</article>

<article aria-labelledby="paper-minimax-m4" style="margin: 1.5em 0; padding: 1.25em 1.4em; border: 1px solid var(--line-color, #d5d8df); border-radius: 12px;">
  <p style="font-size: .85em; margin: 0 0 .45em;">MiniMax · 2026 · arXiv:2612.11484</p>
  <h2 id="paper-minimax-m4" style="margin: 0 0 .45em; border: 0;">MiniMax-M4</h2>
  <p style="margin: 0 0 .7em;">算力约束下的智能扩展 · Scaling Model Intelligence Under Compute Constraints</p>
  <p style="margin: 0 0 1em;">2.74T 参数的原生多模态 MoE 模型，每 token 激活 66B，上下文窗口 100 万 token。报告用 MSA2 稀疏注意力与 MFlashKV 把运行时 KV 缓存卸载到 SSD，并在 28 个领域专家上做强化学习后蒸馏回一个模型。阅读器提供逐句中英对照、术语释义和可交互图表。</p>
  <p style="margin: 0; display: flex; flex-wrap: wrap; align-items: center; gap: .5em 1em;">
    <a class="btn" href="/papers/minimax-m4/">打开中英对照阅读器</a>
    <a href="https://arxiv.org/abs/2612.11484">论文原文</a>
  </p>
</article>
