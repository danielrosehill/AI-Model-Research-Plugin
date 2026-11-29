---
name: complementary-plugins
description: List and install plugins that complement ai-model-research: ai-eval, batch-inference, hebrew-ai-tools. Use on "related plugins".
---

# Complementary plugins

Plugins that split a job with `ai-model-research` or hand work to and from it.

| Plugin | Marketplace | What it adds | Repo |
|--------|-------------|--------------|------|
| `ai-eval` | `danielrosehill` | Evaluate AI models for a real job, starting from start-eval: define the objective and workload, draw candidates from the live OpenRouter catalogue,… | https://github.com/danielrosehill/AI-Eval |
| `batch-inference` | `danielrosehill` | Batch inference for bulk LLM jobs across cloud and local backends: read OpenRouter's model lists, compare batch vs sync cost, evaluate models, and… | https://github.com/danielrosehill/Batch-Inference |
| `hebrew-ai-tools` | `danielrosehill` | Hebrew AI builders' kit: Hebrew LLM evaluation, Hebrew dataset discovery, and a router to the Hebrew AI models, datasets, benchmarks and community… | https://github.com/danielrosehill/Hebrew-AI-Tools |

## Procedure

1. Show the table above. Mark any plugin already installed (`claude plugins list`).
2. For each one the user wants, install it:
   ```bash
   claude plugins marketplace add danielrosehill/Claude-Code-Plugins   # once per machine
   claude plugins install ai-eval@danielrosehill
   claude plugins install batch-inference@danielrosehill
   claude plugins install hebrew-ai-tools@danielrosehill
   ```
3. If the user's setup discovers skills on demand instead of installing plugins (a skills catalogue or
   gateway), say so and don't install: search the catalogue for the plugin name instead.

## How they fit

- ai-model-research shortlists models, ai-eval tests them on the real job, batch-inference runs the winner at scale.
- ai-model-research covers model discovery in general, hebrew-ai-tools covers Hebrew models and benchmarks.
