# Module Title (e.g., Scaled Dot-Product Attention from Scratch)

## 1. Objective
Briefly state what is being implemented and why it matters.

## 2. Math & Tensor Shapes
- **Input:** `x` of shape `(B, T, D)`
- **Intermediate:** ...
- **Output:** `y` of shape `(B, T, D)`

## 3. Verification & Benchmarks
- [ ] Forward pass parity against PyTorch (`torch.allclose` with `atol`/`rtol`)
- [ ] Backward pass / gradient parity (`torch.autograd.gradcheck` or `.grad` comparison)
- [ ] Edge cases tested (e.g., `float16`/`bfloat16`, masking, batch size 1, extreme values)

| Implementation | Forward Time (ms) | Peak VRAM (MB) | Max Abs Diff |
| :--- | :--- | :--- | :--- |
| Handwritten | — | — | — |
| PyTorch Built-in | — | — | `0.0` (ref) |

## 4. Bugs Hit & Code-Review Notes
- **Bug:** _What broke or silently produced wrong outputs?_
- **Root Cause:** _Why did it happen?_
- **Review Red Flag:** _What should a reviewer look for to catch this immediately?_

## 5. References
- Paper / PyTorch docs / notes used for reference.
