<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./assets/dusk.svg">
  <img src="./assets/dawn.svg" width="100%" alt="Jintao Xu · Agentic RL / Multimodal Inference">
</picture>

<p align="center">
  <a href="https://taoger-xu.github.io/note/blog/"><b>技术博客</b></a>　·　
  <a href="https://taoger-xu.github.io/note/">学习笔记</a>　·　
  <a href="https://github.com/pulls?q=is%3Apr+author%3ATaoger-Xu+is%3Apublic">开源贡献</a>　·　
  <a href="mailto:2199272090@qq.com">联系我</a>
</p>

嗨，我是 **Jintao Xu** 👋，国防科技大学计算机科学方向的博士生，研究 AI Agent 和智能体强化学习。

最近我在做两件事。一件是让小模型学会在解题时调用工具，另一件是把多模态模型从接收输入到输出语音的过程，写成能逐步读懂的推理引擎。

### 🛠️ 最近在做

<table>
<tr>
<td width="50%" valign="top">
<a href="https://github.com/Taoger-Xu/Step-wise-OPD"><img src="./assets/opd.svg" width="100%" alt="Step-wise OPD · 小模型工具推理蒸馏"></a>

**1.7B 的模型能从 4B 教师那里学到多少？**

我复现了 SOD 的多轮工具推理蒸馏。从冷启动 SFT 到第 170 步，Qwen3-1.7B 在 AIME 2024 和 2025 上的 mean@32 两项均值从 **21.36% 提升至 41.41%**。

[源码](https://github.com/Taoger-Xu/Step-wise-OPD) · [复现手记](https://github.com/Taoger-Xu/Step-wise-OPD/blob/main/site/post.md) · [运行指南](https://github.com/Taoger-Xu/Step-wise-OPD/blob/main/site/guide.md)

</td>
<td width="50%" valign="top">
<a href="https://github.com/Taoger-Xu/nano-vllm-omni"><img src="./assets/omni.svg" width="100%" alt="nano-vllm-omni · 全模态推理引擎"></a>

**一段语音回答是怎么生成的？**

从 Qwen2.5-Omni 的 Thinker 到 Talker，再到音频输出，我把各阶段拆开，方便跟踪每一步如何调度请求、复用 KV Cache 和流式传递结果。

[源码](https://github.com/Taoger-Xu/nano-vllm-omni) · [项目文档](https://taoger-xu.github.io/nano-vllm-omni/) · [在 Colab 运行](https://colab.research.google.com/github/Taoger-Xu/nano-vllm-omni/blob/main/notebooks/colab_runner.ipynb)

</td>
</tr>
</table>

### 🧩 开源贡献

我在 [vLLM-Omni](https://github.com/vllm-project/vllm-omni) 的 MiniMax-H3 图像生成管线里，跟进了两个分别发生在文本编码和扩散去噪阶段的问题。

| 阶段 | 我的改动 | PR |
| --- | --- | --- |
| 扩散去噪 | 在 `_denoise()` 中上报去噪进度，让调用方能看到生成到了哪一步。 | [#11979 · 已合并](https://github.com/vllm-project/vllm-omni/pull/11979) |
| 文本编码 | 提交修复，让 `_encode_text()` 触发顺序卸载钩子 `SequentialOffloadHook`。 | [#12380 · 查看进展](https://github.com/vllm-project/vllm-omni/pull/12380) |

### 📚 从博客里挑了几篇

**推理系统**　[如何设计一个轻量推理引擎？从 Mini-SGLang 说起](https://taoger-xu.github.io/note/blog/mini-sglang/) · [FlashAttention 课程笔记](https://taoger-xu.github.io/note/course/cs336/lecture/flashattention/)

**强化学习**　[RL-Infra 应该如何设计？以 verl 为例](https://taoger-xu.github.io/note/blog/rl-infra-design-verl/) · [PPO、DPO、GRPO 和 GSPO 实践](https://taoger-xu.github.io/note/blog/rl-practice-ppo-dpo-grpo-gspo/)

**模型训练**　[MoE 训练：从第一性原理到 DeepSeek-V3](https://taoger-xu.github.io/note/blog/moe-training/)

[去博客看更多文章 →](https://taoger-xu.github.io/note/blog/)

---

📮 正在寻找科研实习机会。欢迎聊智能体训练和多模态推理，也可以直接发邮件到 [2199272090@qq.com](mailto:2199272090@qq.com)。
