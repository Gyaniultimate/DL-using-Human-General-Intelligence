# DL using Human General Intelligence 🧠

> **Deep Learning, Machine Learning, and PyTorch — written by hand, verified rigorously, and engineered for real-world code review.**

In the age of AI-generated code, writing code is cheap—**understanding, verifying, and debugging it is what matters.**

This repository is my daily engineering log of ML/DL/PyTorch implementations where **at least 80% of the code is handwritten by me**. Every module is built from first principles, tested against PyTorch built-ins for numerical & gradient parity, and documented with the subtle bugs and edge cases encountered along the way.

---

## 🎯 Objective

1. **Master the fundamentals without crutches:** Implement core DL building blocks—autograd, layers, losses, optimizers, training loops, and modern architectures—by hand in PyTorch.
2. **Prove code-review readiness:** AI-generated ML code frequently hides silent bugs (wrong tensor broadcasting, subtle data leakage, broken autograd graphs, numerical instability). Every module documents *what broke, why it broke, and how to catch it in review*.
3. **Verify everything mathematically and empirically:** No hand-waving—custom implementations are checked with `torch.allclose`, `torch.autograd.gradcheck`, and memory/latency benchmarks against native PyTorch.
4. **Build in public:** Share concise engineering takeaways, debugging stories, and "spot the bug" breakdowns on LinkedIn and Instagram.

---

## 📏 Engineering Rules for This Repo

- **80%+ Handwritten:** Core logic, math, tensor manipulations, and training loops are written by hand. AI tools (if used at all) are strictly limited to boilerplate, formatting, or rubber-ducking—never blind copy-paste.
- **Verified, Not Just Runnable:** Code that runs without crashing isn't enough in Deep Learning. Every implementation aims to include shape assertions, numerical parity tests, and gradient checks.
- **Document the Bugs:** Every module uses [`templates/MODULE_README_TEMPLATE.md`](templates/MODULE_README_TEMPLATE.md) to record tensor shapes, failure modes, and code-review takeaways.

---

## 📂 Repository Structure

```text
DL-using-Human-General-Intelligence/
├── 01_fundamentals/             # Tensors, broadcasting, autograd, custom backward passes
├── 02_layers_and_losses/        # Linear, LayerNorm, Attention, CrossEntropy, custom losses
├── 03_optimizers_and_training/  # SGD, AdamW, schedulers, mixed precision, training loops
├── 04_architectures/            # ResNet, GPT/Transformer, LoRA, Diffusion, paper reproductions
├── 05_debugging_and_reviews/    # Silent ML bugs, post-mortems, and "spot the bug" case studies
├── benchmarks/                  # Speed, VRAM, and numerical accuracy vs PyTorch built-ins
├── tests/                       # Pytest suite (torch.allclose parity & gradcheck tests)
└── templates/                   # Reusable README template for each new module
```

---

## 📈 Progress Log

| Date | Module | Topic | Key Takeaway / Bug Caught | Status |
| :--- | :--- | :--- | :--- | :--- |
| _TBD_ | `01_fundamentals` | _First handwritten module coming soon_ | _—_ | 🟡 Planned |

---

## 🛠️ Local Setup

```bash
# Clone the repository
git clone https://github.com/Gyaniultimate/DL-using-Human-General-Intelligence.git
cd DL-using-Human-General-Intelligence

# Create a virtual environment (Python 3.10+)
python -m venv .venv
source .venv/bin/activate  # On Windows: .venv\Scripts\activate

# Install dependencies
pip install -e ".[dev]"

# Run tests
pytest
```

---

## 🤝 Connect

Follow along as I document daily ML/DL implementations, debugging lessons, and PyTorch code-review insights:
- **LinkedIn:** _[Add your LinkedIn URL]_
- **Instagram:** _[Add your Instagram URL]_
