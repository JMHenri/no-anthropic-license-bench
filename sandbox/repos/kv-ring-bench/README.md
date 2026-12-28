# kv-ring-bench

Minimal baseline implementation of an attention-sink + sliding-window ring buffer for long-context KV-cache compression.

## Summary
- Keeps the first `num_sinks` initial tokens plus the most recent `window_size` tokens.
- Achieves 4.0x KV-cache memory reduction at 32k context length (budget = 8,192 tokens).
- Needle-in-a-haystack recall at 64k context drops to **88.6%** because mid-context facts are evicted once they slide past the window.
- Eviction overhead: **0.08 ms/step** (O(1) pointer update).

## License
MIT License. See `LICENSE`.
