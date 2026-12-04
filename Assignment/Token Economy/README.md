# Assignment 3 – Token Economy

## Aim
To compare the token usage of an original prompt and an optimized prompt, and calculate the tokens saved through prompt optimization.

## Overview
The notebook uses the `tiktoken` library to tokenize prompts. It displays the original and optimized prompts, counts their tokens, calculates the number of tokens saved, and reports the percentage reduction.

The notebook uses the `cl100k_base` encoding.

## Key Concepts
- Tokenization
- Prompt Optimization
- Token Counting
- Token Savings
- Token Reduction Percentage

## Requirements
- Python
- Tiktoken
- Jupyter Notebook

## Installation
```bash
python -m pip install tiktoken ipykernel
```

## How to Run
1. Open `Token Economy.ipynb` in VS Code.
2. Select the `.venv` Python kernel.
3. Ensure tiktoken is installed in the selected environment.
4. Click Run All.
5. Save the notebook using Ctrl + S.

## Output
The notebook displays:
- Original Prompt
- Optimized Prompt
- Original Tokens
- Optimized Tokens
- Tokens Saved
- Token Reduction (%)
