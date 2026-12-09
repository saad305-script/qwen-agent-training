# qwen-agent-training

Fine-tune a small Qwen model (LoRA) on a free Colab T4 so it becomes "مساعد سعد".
First task: identity + Saudi-Arabic answer style, using 42 synthetic examples (no private data).

- `qwen_saad_assistant_lora.ipynb` the Colab notebook (GPU mode: Qwen2.5-1.5B-Instruct, CPU smoke-test mode: Qwen2.5-0.5B-Instruct, 3 steps)
- `train.jsonl` training examples (chat format)
- `eval_prompts.json` prompts used for before/after comparison
- `make_data.py` regenerates the data
- `PLAN.md` full plan and roadmap

Open in Colab: https://colab.research.google.com/github/saad305-script/qwen-agent-training/blob/main/qwen_saad_assistant_lora.ipynb
