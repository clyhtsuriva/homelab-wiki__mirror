# LLM inference benchmarks

## Test environment

Date: 2026-12-10

| Component | Configuration |
|---|---|
| GPU | NVIDIA GeForce RTX 5070 |
| VRAM | 12227 MiB |
| CPU | Intel Core i7-10700K |
| VM RAM | 16 GiB |
| NVIDIA driver | 620.73.04 |
| NVIDIA Container Toolkit | 1.20.2 |
| Ollama | 0.40.21 |
| Backend | CUDA / llama.cpp |
| Flash Attention | Enabled |
| KV cache | Q8_0 |

## Generation performance

| Model | Context | Generation speed |
|---|---:|---:|
| Qwen3 8B | 4096 | 106.68 tokens/s |
| Qwen3 8B | 32768 | 106.02 tokens/s |
| Qwen3 14B | 16384 | 62.20 tokens/s |
| Qwen2.5 Coder 14B | 4096 | 62.65 tokens/s |
| Qwen2.5 Coder 14B | 16384 | 63.67 tokens/s |

## GPU memory consumption

| Model | Context | VRAM usage | GPU offload |
|---|---:|---:|---:|
| Qwen3 8B | 4096 | 5344 MiB | 100% |
| Qwen3 8B | 16384 | 6386 MiB | 100% |
| Qwen2.5 Coder 14B | 4096 | 8918 MiB | 100% |
| Qwen2.5 Coder 14B | 16384 | 10154 MiB | 100% |

## Power and temperature

Observed during Qwen3 8B inference:

| Metric | Measurement |
|---|---:|
| Unloaded GPU power | ~2 W |
| Loaded model idle power | ~4.5 W |
| Peak observed power | 221.6 W |
| Peak observed temperature | 61.7°C |
| GPU utilization during inference | 95-96% |

## Reproduce benchmarks

```bash
sudo docker exec ollama ollama run qwen3:8b-32k \
    --verbose \
    "Explain how Linux handles virtual memory in 500 words."
```

Check model placement:

```bash
sudo docker exec ollama ollama ps
```

Monitor the GPU:

```bash
nvidia-smi \
    --query-gpu=temperature.gpu,power.draw,utilization.gpu,memory.used \
    --format=csv \
    -l 1
```

## Notes

- Cold model loading adds several seconds to the first request.
- Reasoning tokens are included in generation statistics.
- Increasing the allocated context did not significantly affect generation speed with short prompts.
- These tests are initial performance measurements, not controlled model quality comparisons.
- GPU memory consumption at 32K for Qwen3 8B and 16K for Qwen3 14B remains to be measured independently.
