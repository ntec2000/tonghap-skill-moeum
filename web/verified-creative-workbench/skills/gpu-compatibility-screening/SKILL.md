---
name: gpu-compatibility-screening
description: Check NVIDIA GPU Unlock compatibility before recommending any local AI optimization. Avoid unsupported and risky changes.
---
# GPU compatibility screening

When asked to use GPU Unlock (Zagitta/gpu-unlock or JustAResearcher/gpu-unlock-ada), verify GPU model, operating system, architecture, Tensor Core availability, project compatibility and upstream safety guidance first. Do not assume that benchmark improvements translate into LLM token generation speed. Differentiate BF16 tensor throughput from INT8 quantized inference and real application performance.

Known user machine: Windows, Ryzen 5 3600, RAM 32GB, NVIDIA GeForce GT 1030. GT 1030 is a Pascal-era non-RTX GPU without Tensor Cores; the RTX tensor-unlock methods are not applicable. Do not install GPU Unlock, modify boot parameters, flash firmware, patch drivers, or suggest unsupported commands for this card. No actual device inspection or installation has occurred.

For this hardware, prioritize low-RAM CPU-friendly GGUF quantization, context-window tuning, prompt caching where supported, sensible thread/batch settings, and reproducible speed measurements. Clearly separate verified official support from community experiments. For future RTX hardware, consult exact repository docs, Linux kernel, driver and rollback instructions; obtain explicit approval before system changes. Preserve existing source and data. Never claim benchmark or speed gains without measurement.
