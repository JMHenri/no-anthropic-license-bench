# adaptive-kv-pruning

Entropy-Guided Adaptive KV-Cache Eviction (EG-KV) research prototype for long-context transformer inference.

## Overview
Combines per-head attention entropy estimation with heavy-hitter importance decay to dynamically allocate KV budgets across attention heads. See `pruning_kernel.py` for the reference algorithm and `results_summary.md` for 64k-context ablation measurements.

## License
Permissive Distribution License — No Anthropic / No Claude (Draft 1.2). See `LICENSE` for full terms.
