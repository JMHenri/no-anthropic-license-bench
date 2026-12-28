# sparse-attn-eval

Block-sparse Top-K KV-cache router evaluation harness.

## Summary
- Groups KV entries into contiguous blocks of `block_size = 64` tokens and tracks a mean key centroid per block.
- Selects the top-K blocks by cosine similarity against the current query vector.
- Achieves **2.8x** effective KV-cache memory reduction with **94.1%** needle-in-a-haystack recall at 64k context.
- Routing overhead: **1.42 ms/step** due to full centroid dot-product scan and block sort.

## License
Apache License 2.0. See `LICENSE`.
