# LLM Training Phases Checklist

A practical checklist connecting the training phases of large language models to everyday decisions about prompting, evaluation, and model selection. When you understand what happened during pretraining versus post-training, you can predict which behaviors will respond to better instructions and which ones reflect baked-in constraints.

## Who this is for

Developers working with LLMs who want to:
- Troubleshoot unexpected model behavior by tracing it to a training phase
- Choose between models based on documented training differences
- Write more effective prompts by understanding what training shaped
- Recognize when a limitation requires a different model rather than better prompting

## How to use it

The checklist in `CHECKLIST.md` walks through pretraining, supervised fine-tuning, and reinforcement learning, with one decision or check per phase. The CSV version (`checklist.csv`) is suitable for project tracking tools. Use it when:
- Evaluating a new model's documentation
- Debugging a prompt that isn't working as expected
- Planning which behaviors to test before deployment
- Deciding whether to try prompt engineering or switch models

## Limitations

This checklist reflects patterns documented in public model cards and research papers as of late 2025. Training methods evolve, and proprietary models may use undisclosed techniques. The checklist cannot predict every behavior, and some limitations appear only in production. Always test against your own use case.

## Contributing

Submit issues or pull requests with specific training phase behaviors documented in public model cards or peer-reviewed papers.

## Further reading

- [Understanding the Training Phases of LLMs](https://www.techaimag.com/ai-news/understanding-the-training-phases-of-llms)
- [Client Challenge (nature.com)](https://www.nature.com/articles/s41586-025-09422-z)
- [Claude 4 model card (anthropic.com)](https://www.anthropic.com/claude-4-model-card)
- [Learning to reason with LLMs (openai.com)](https://openai.com/index/learning-to-reason-with-llms/)
- [d1: Scaling Reasoning in Diffusion Large Language Models via Reinforcement Learning (proceedings.neurips.cc)](https://proceedings.neurips.cc/paper_files/paper/2025/hash/52190a0362148d179f1cbd9080956872-Abstract-Conference.html)
- [DCR: Quantifying Data Contamination in LLMs Evaluation (aclanthology.org)](https://aclanthology.org/2025.emnlp-main.1173/)
- [Secrets of DeepSeek AI Model Revealed in Landmark Paper (scientificamerican.com)](https://www.scientificamerican.com/article/secrets-of-chinese-ai-model-deepseek-revealed-in-landmark-paper/)
- [Heisenberg Institute (heisenberg.institute)](https://www.heisenberg.institute)