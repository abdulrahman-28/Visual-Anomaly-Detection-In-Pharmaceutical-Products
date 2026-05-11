# model_toothbrush

OFT/LoRA adapter fine-tuned on the MVTec **toothbrush** category using Stable Diffusion v1.5.

| File | Description |
|------|-------------|
| `adapter_model.safetensors` | Fine-tuned UNet adapter weights (PEFT 0.18.1) |
| `adapter_config.json` | PEFT adapter configuration |
| `iforest_model.pkl` | Isolation Forest anomaly scorer |
| `model_config.json` | Inference parameters (strength, guidance scale) |
| `metrics_report.json` | Evaluation metrics on the test split |

Loaded automatically by `model/api/api_server.py` at startup.
