# Feedback Loop Engine

Structured self-improvement loops for LLM outputs — generate, evaluate, refine, converge. With 5 exit strategies.

## Overview

### Loop Architecture
```
[Generate] → [Evaluate] → [Score] → [Exit Check]
     ↑                                    │
     └──────── [Refine] ←─────────────────┘
                  (if score < threshold)
```

### 5 Exit Strategies

1. **Quality Threshold**: Exit when score ≥ target
2. **Convergence**: Exit when improvement < epsilon for N iterations
3. **Budget Exhaustion**: Exit when token budget consumed
4. **Time Limit**: Exit at wall-clock deadline
5. **Diminishing Returns**: Exit when cost-per-improvement-point exceeds limit

### Anti-Patterns
- Loop without exit = infinite cost
- Evaluator weaker than generator = false confidence
- Refining without specific feedback = random walk
- Too many iterations = overthinking (quality can degrade)

## Topics

`feedback-loop` `self-improvement` `ai-agents` `iterative-refinement` `convergence`

## License

MIT

## Author

Built by [Ankit Ambrish Trikha](https://github.com/aambrishtrikha-commits)
