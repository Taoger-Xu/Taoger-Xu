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
<a href="https://github.com/Taoger-Xu/Step-wise-OPD/blob/main/site/post.md"><img src="./assets/opd-ridge-v2.svg" width="100%" alt="Step-wise OPD · 日落山谷中通往峰顶的阶梯"></a>
<p><strong><a href="https://github.com/Taoger-Xu/Step-wise-OPD">Step-wise OPD · 小模型工具推理蒸馏</a></strong></p>
<p>用 4B 教师逐步指导 Qwen3-1.7B 调用工具解题。训练到第 170 步，AIME 2024/2025 的 mean@32 均值从 <strong>21.36% 提升到 41.41%</strong>。</p>
<p><a href="https://github.com/Taoger-Xu/Step-wise-OPD/blob/main/site/post.md">复现手记</a> · <a href="https://github.com/Taoger-Xu/Step-wise-OPD/blob/main/site/guide.md">运行指南</a></p>
</td>
<td width="50%" valign="top">
<a href="https://taoger-xu.github.io/nano-vllm-omni/"><img src="./assets/omni-ridge-v2.svg" width="100%" alt="nano-vllm-omni · 月夜山谷中的声波"></a>
<p><strong><a href="https://github.com/Taoger-Xu/nano-vllm-omni">nano-vllm-omni · 全模态推理引擎</a></strong></p>
<p>跟着 Qwen2.5-Omni 的一次语音回答，从 Thinker 读到 Talker，看看引擎如何调度请求、复用 KV Cache，再把音频一段段送出来。</p>
<p><a href="https://taoger-xu.github.io/nano-vllm-omni/">项目文档</a> · <a href="https://colab.research.google.com/github/Taoger-Xu/nano-vllm-omni/blob/main/notebooks/colab_runner.ipynb">在 Colab 运行</a></p>
</td>
</tr>
</table>

### 🤝 开源贡献

<img src="./assets/pr-accelerator.svg" width="21" height="21" align="absmiddle" alt=""> &nbsp; **[vLLM-Omni](https://github.com/vllm-project/vllm-omni)** &nbsp; ★ 8.5k &nbsp; · &nbsp; 已合并 [#11979](https://github.com/vllm-project/vllm-omni/pull/11979) &nbsp; · &nbsp; 已提交 [#12380](https://github.com/vllm-project/vllm-omni/pull/12380)<br>
为 MiniMax-H3 图像生成补充去噪进度上报，并提交文本编码阶段的模型卸载修复。

### 🎓 在学的课程

| 课程 | 我的作业与笔记 |
| :--- | :--- |
| **[Stanford CS336](https://cs336.stanford.edu/)**<br>从零构建语言模型 | [并行计算 Lab](https://taoger-xu.github.io/note/course/cs336/lab/parallelism/) · [FlashAttention](https://taoger-xu.github.io/note/course/cs336/lecture/flashattention/) · [课程笔记](https://taoger-xu.github.io/note/course/cs336/) |
| **[CMU 11-768](https://www.cmu-agents.com/)**<br>AI 智能体 | [工具调用](https://taoger-xu.github.io/note/course/cmu-agent/#agent-capabilities-1-tool-use) · [多智能体协作](https://taoger-xu.github.io/note/course/cmu-agent/#agent-capabilities-4-planning-task-decomposition-and-multi-agent-coordination) · [课程笔记](https://taoger-xu.github.io/note/course/cmu-agent/) |
| **[UC Berkeley CS285](https://rail.eecs.berkeley.edu/deeprlcourse/)**<br>深度强化学习 | [HW1 模仿学习](https://taoger-xu.github.io/note/course/cs285/lab/hw1-imitation-learning/) · [HW2 策略梯度](https://taoger-xu.github.io/note/course/cs285/lab/hw2-policy-gradients/) · [HW3 DQN 与 SAC](https://taoger-xu.github.io/note/course/cs285/lab/hw3-dqn-sac/)<br>[HW4 大模型强化学习](https://taoger-xu.github.io/note/course/cs285/lab/hw4-llm-rl/) · [HW5 离线强化学习](https://taoger-xu.github.io/note/course/cs285/lab/hw5-offline-rl/) · [课程笔记](https://taoger-xu.github.io/note/course/cs285/) |

### 📚 从博客里挑了几篇

**推理系统**　[如何设计一个轻量推理引擎？从 Mini-SGLang 说起](https://taoger-xu.github.io/note/blog/mini-sglang/) · [FlashAttention 课程笔记](https://taoger-xu.github.io/note/course/cs336/lecture/flashattention/)

**强化学习**　[RL-Infra 应该如何设计？以 verl 为例](https://taoger-xu.github.io/note/blog/rl-infra-design-verl/) · [PPO、DPO、GRPO 和 GSPO 实践](https://taoger-xu.github.io/note/blog/rl-practice-ppo-dpo-grpo-gspo/)

**模型训练**　[MoE 训练：从第一性原理到 DeepSeek-V3](https://taoger-xu.github.io/note/blog/moe-training/)

[去博客看更多文章 →](https://taoger-xu.github.io/note/blog/)

---

📮 正在寻找科研实习机会。欢迎聊智能体训练和多模态推理，也可以直接发邮件到 [2199272090@qq.com](mailto:2199272090@qq.com)。
