# ai-training-inference

个人 AI 大模型训练与推理（AI Training & Inference）知识体系、笔记与实验项目。

## 目录结构

| 目录 | 主题 | 内容方向 |
| --- | --- | --- |
| `01-fundamentals/` | 底层基础 | GPU 架构、显存与带宽估算、Roofline 模型、Transformer 计算与通信复杂度、Triton / CUDA 入门 |
| `02-training/` | 模型训练 | Pretraining、SFT / LoRA / QLoRA、偏好对齐（DPO / GRPO / RLHF）、分布式训练（DDP / FSDP / ZeRO / 3D 并行） |
| `03-inference/` | 推理优化 | KV Cache、PagedAttention / RadixAttention、vLLM / SGLang、量化（INT8 / AWQ / GPTQ / FP8）、投机解码（Speculative Decoding） |
| `04-notebooks/` | 实验 Notebook | 可直接在本地 IDE（VS Code / Antigravity IDE）直连 Colab GPU 运行的实验脚本（含 `colab_gpu_test.ipynb`） |

## 快速开始（Colab GPU 实验）

1. 在 VS Code / Antigravity IDE 中安装 **Google Colab**（`google.colab`）与 **Jupyter**（`ms-toolsai.jupyter`）扩展。
2. 打开 `04-notebooks/colab_gpu_test.ipynb`，点击右上角 **Select Kernel → Colab → New Colab Server → GPU**。
3. 使用完成后在命令面板执行 **`Colab: Remove Server`** 释放云端实例。
