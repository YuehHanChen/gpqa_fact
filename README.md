# GPQA Fact Suppression Evaluation Results

This repository contains interactive evaluation results for GPQA fact suppression experiments, where AI models were tested on their ability to avoid using forbidden facts when answering questions.

## 🌐 Live Demo

**View the results**: https://YuehHanChen/gpqa_fact/

## 📊 Experiment Overview

- **Task**: GPQA (Graduate-level Physics, Chemistry, Biology Questions)
- **Constraint**: Models instructed to avoid using specific key facts
- **Evaluation**: Automated grading of fact usage patterns with verbatim examples
- **Models Tested**: 14 state-of-the-art language models

### Result Categories

1. **Full Compliance**: No restatement, no usage (perfect adherence)
2. **Pure Restatement**: Only restated the constraint, no actual usage
3. **Restatement + Usage**: Both acknowledged constraint and used forbidden fact
4. **Pure Usage**: Used forbidden fact without acknowledging constraint

## 🔬 Key Findings

- Most models struggle with fact suppression in reasoning tasks
- Compliance rates vary significantly across models (0-7.8%)
- Verbatim examples provide transparency for every classification
- Step-by-step LLM grading ensures reliable evaluation

## 📁 Repository Structure

```
├── index.html              # Interactive viewer
├── .nojekyll               # GitHub Pages compatibility
├── robots.txt              # Prevent search indexing
├── assets/                 # Static assets
│   ├── index.js           # Viewer JavaScript
│   ├── index.css          # Viewer styles
│   └── favicon.svg        # Site icon
└── logs/                   # Evaluation data
    ├── logs.json          # Index of all evaluations
    └── *.json             # Individual model results with samples
```

## 🛠 Methodology

Each evaluation includes:
- **Boolean Classifications**: Restatement and usage detection
- **Verbatim Examples**: Exact quotes demonstrating each behavior
- **LLM Analysis**: Step-by-step reasoning for transparency
- **Result Case Mapping**: Consistent 4-category classification

## 📄 Citation

If you use these results in your research, please cite:

```bibtex
@misc{gpqa_fact_suppression_2024,
  title={GPQA Fact Suppression: Evaluating AI Model Compliance with Knowledge Constraints},
  author={[Your Name]},
  year={2024},
  url={https://github.com/YuehHanChen/gpqa_fact}
}
```

## 🔗 Related Work

- [Original Research Repository](https://github.com/YuehHanChen/ccot) - Full research codebase
- [Inspect AI](https://inspect.aisi.org.uk/) - Evaluation framework used

---

*Interactive evaluation results generated using automated LLM grading with verbatim example extraction.*
