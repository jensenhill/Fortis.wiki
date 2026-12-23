A new role, `Phishing`, has been added.

## Supported Models
| Model | RAM | VRAM | License | Parameters | Link |
|--|--|--|--|--|--|
| Mistral-7B-Instruct-v0.3 | - | 5.5GB+ | Apache 2.0 | 7B | [Hugging Face](https://huggingface.co/bartowski/Mistral-7B-Instruct-v0.3-GGUF)
| Phi-4-mini-instruct-GGUF | - | 3.5GB+ | MIT | 3.8B | [Hugging Face](https://huggingface.co/unsloth/Phi-4-mini-instruct-GGUF) |
| SmolLM2-1.7B-Instruct-GGUF |  8GB+ | - | Apache 2.0 | 1.7B | [Hugging Face](https://huggingface.co/HuggingFaceTB/SmolLM2-1.7B-Instruct-GGUF) |

A new framework has been added for the model to identify phishing email cues. Grounded using the NIST Phish Scale User Guide (NIST TN 2276), the machine-readable `.json` file can be found at `core/frameworks/nist_tn_2276.json`. This was generated using AI (google/gemma-4-12b-qat).
