# 03 - 推理优化（Inference）

记录大模型推理引擎与加速方法：
- Prefill / Decode 两阶段特征与指标（TTFT / TPOT / ITL / 吞吐）
- KV Cache 显存管理、Continuous Batching、Chunked Prefill、PagedAttention
- 推理框架实践（vLLM、SGLang、TensorRT-LLM）
- 模型量化（AWQ / GPTQ / SmoothQuant / FP8）与投机解码（Speculative Decoding）
