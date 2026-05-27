# AI Learning — Deep Dive Scripts

My personal hands-on journey learning AI/LLM concepts from scratch. Each script is standalone, runnable, and teaches one concept in depth.

## Scripts (in learning order)

| # | Script | Concept | What it does |
|---|--------|---------|-------------|
| 1 | `bigram_lm.py` | Language Models | Build a character-level bigram model on Shakespeare |
| 2 | `tokenization_deep_dive.py` | Tokenization | Character, Word & BPE tokenizers from scratch |
| 3 | `embeddings_deep_dive.py` | Embeddings | Word embeddings, positional encoding, PCA visualization |
| 4 | `visualize_embeddings.py` | Visualization | 2D word clusters, similarity heatmaps, analogy arrows |
| 5 | `cosine_similarity_explained.py` | Cosine Similarity | Step-by-step formula, 8 examples, cosine vs euclidean |
| 6 | `cosine_problems.py` | Cosine Pitfalls | 7 known problems — hubness, anisotropy, curse of dimensionality |
| 7 | `self_attention_deep_dive.py` | Self-Attention | Single-head, multi-head, causal masking, transformer blocks |
| 8 | `attention_math_explained.py` | Attention Math | Manual Q×K^T/√d_k calculation, step-by-step with visuals |
| 9 | `mini_gpt.py` | Full GPT | Complete GPT (~10M params) — trains on Shakespeare |

## How to Run
```bash
pip install torch matplotlib
python3 bigram_lm.py
```

## Related
YouTube series using these concepts: [AI Ka Raaz](https://github.com/selfcompiler/ai-ka-raaz)
