# Samaira-
First Open Source 5 Billion Parameter Hinglish Emotional AI Creator: Yash Dubey, New Delhi, India Status: 🔴 Actively Training — TPU v6e-4 (Google TRC Program) Target: ACL 2026 Paper Submission License: Apache 2.0 (upon release)
Here is the complete README.md content — copy and paste this exactly:

---

# Samaira 🌸
### First Open Source 5 Billion Parameter Hinglish Emotional AI

**Creator:** Yash Dubey, New Delhi, India
**Status:** 🔴 Actively Training — TPU v6e-4 (Google TRC Program)
**Target:** ACL 2026 Paper Submission
**License:** Apache 2.0 (upon release)

---

## What is Samaira?

Samaira is the first open source 5 billion parameter emotional AI model designed specifically for **Hinglish** — the Hindi-English code-switched language used by over 56% of Indian social media users and 93% of native Hindi speakers on the internet.

Despite this massive user base, no dedicated open source emotional AI model exists for Hinglish today. Samaira is being built to fill this gap entirely.

---

## Novel Contributions

Three technical contributions that do not currently exist in published literature:

1. **Soundex Encoding** — integrated into the embedding layer for Hinglish orthographic normalization across spelling variations
2. **Multi-Task Language Prediction** — dual objectives predicting both next word and next language simultaneously to master code-switching
3. **Neural Personality Embedding** — personality embedded directly into model weights rather than prompts

---

## Architecture

| Component | Value |
|---|---|
| Parameters | 5 Billion |
| Layers | 32 |
| Hidden Dimension | 3584 |
| Attention | Grouped Query Attention (32Q / 8KV) |
| Activation | SwiGLU |
| Normalization | RMSNorm Pre-Norm |
| Position Encoding | RoPE |
| Vocabulary | 50,272 |
| Context Length | 512 tokens |
| Framework | JAX 0.6.2 + Flax |
| Training Hardware | Google TPU v6e-4 (TRC Program) |

Additional novel components: PersonaFuse MoE, HOMER Humor Framework, nBERT Emotion Projector, ECR Head, StateTransitionGraph GRU

---

## Training

- **Dataset:** 2,763,846 deduplicated Hinglish emotional conversation examples
- **Hardware:** Google TPU v6e-4 pod, 8 devices, FSDP sharding
- **Approved under:** Google TPU Research Cloud — project-samaira-494918

---

## Evaluation Targets

| Benchmark | Purpose |
|---|---|
| GLUECoS | Hindi-English code-switching |
| LongEmotion | Long-form emotional understanding |
| Empathetic Dialogues | Empathy and emotional response |
| CM-DailyDialog | Multilingual daily conversation |

---

## Release Plan

Upon ACL 2026 paper submission, the following will be fully released under **Apache 2.0**:

- Model weights (Safetensors + GGUF Q4_K_M)
- Training code
- Dataset
- Tokenizer
- Gradio inference interface on Hugging Face Spaces

---

## Prior Work

- [Rishika v2 3B GGUF](https://huggingface.co/Yash-07/rishika-v2-3B-GGUF)
- [Rishika v2 LoRA](https://huggingface.co/Yash-07/rishika-v2-lora)
- Hugging Face Profile: [Yash-07](https://huggingface.co/Yash-07)

---

## Contact

**Yash Dubey**
New Delhi, India
yashdubey435@gmail.com

---

*Samaira is being built for the hundreds of millions of Hinglish speakers who currently have no emotional AI built for their language.*

---
