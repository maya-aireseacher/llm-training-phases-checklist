# LLM Training Phases Checklist

## Pretraining Phase

1. **Check the pretraining data cutoff date**  
   The model's knowledge ends where its training data ends; asking about events after that date will produce hallucinations or refusals, not facts.

2. **Look for data composition details**  
   Models trained on more code will handle structured output better, while those with more conversational data may favor natural language explanations over technical precision.

3. **Identify any public dataset overlaps**  
   If your evaluation benchmark appeared in pretraining (even partially), the model may have memorized answers rather than reasoning through them.

4. **Review deduplication and filtering methods**  
   Aggressive filtering can remove niche technical content or domain-specific jargon, leaving gaps in specialized knowledge.

5. **Note the token count and training epochs**  
   More pretraining compute usually means better general reasoning, but diminishing returns set in; some behaviors are fixed here and won't change with better prompts.

6. **Check for documented pretraining artifacts**  
   Known issues like fictional references, format quirks, or repeated phrases trace back to pretraining data and can't be fully removed by post-training.

## Supervised Fine-Tuning Phase

7. **Confirm whether SFT was used**  
   Some models skip supervised fine-tuning entirely and go straight to reinforcement learning, which can make them more sensitive to prompt phrasing.

8. **Review the instruction format**  
   SFT teaches the model how to follow instructions; if few-shot examples degrade performance, the model may have been trained to expect zero-shot queries.

9. **Look for task-specific SFT data**  
   If the model was fine-tuned on coding tasks, it will handle code better than creative writing, and vice versa.

10. **Check the SFT data creation cost**  
    Low SFT budgets suggest minimal human curation, which may leave gaps in edge-case handling or nuanced instruction following.

## Reinforcement Learning Phase

11. **Identify the reward signal**  
    Models trained for helpfulness may refuse fewer queries, while those optimized for harmlessness will refuse more; this tradeoff is baked in.

12. **Test for jailbreak susceptibility**  
    If the model card reports that jailbreaks work with effort, reinforcement learning didn't fully align the model, and adversarial prompts remain a risk.

13. **Look for prompt sensitivity warnings**  
    Some models perform worse with few-shot examples or lengthy conversational history because reinforcement learning optimized for simpler interactions.

14. **Check safety evaluation scenarios**  
    If the model was tested on specific harm categories (hate speech, security advice, etc.), it may refuse those topics even in benign contexts.

15. **Review documented residual failures**  
    Model cards often list known cases where reinforcement learning didn't eliminate problematic behavior; these are your canaries for production testing.

## Cross-Phase Considerations

16. **Compare training cost to performance**  
    A model trained for under US$300,000 may outperform a much more expensive one on specific tasks, depending on how training phases were allocated.

17. **Check for training hour disclosures**  
    Total GPU-hours give a rough sense of model capacity; very low training time suggests a smaller model or less optimization.

18. **Look for mismatches between phases**  
    If pretraining used web text but SFT used only dialogue, the model may struggle with document-style tasks.

19. **Test the limits of prompt engineering**  
    If better instructions don't improve behavior, the issue likely traces to pretraining data or reinforcement learning objectives, not your prompt.

20. **Plan for the next model**  
    When you hit a training-phase limitation, document it so you know what to look for in the next model's card before switching.
