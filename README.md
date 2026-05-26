# 🧪 Python Sample — AI Code Review Test Repo

A small Python project with **intentional code issues** designed to be analyzed by the [AI Code Review Agent](https://github.com/Rajkaudinya/AI_code_review).

## Purpose

Use this repo as a target URL when testing the AI Code Review Agent. The agent will:

1. **Clone** this repository
2. **Analyze** the code structure (AST parsing)
3. **Lint** it with Pylint & Flake8
4. **Run** the test suite with Pytest
5. **Review** findings with Gemini LLM
6. **Refactor** the code (if auto-fix is enabled)

## 🐛 Intentional Issues

| Issue | File | What the Agent Should Catch |
|-------|------|-----------------------------|
| Unused imports | `sample.py` | `os`, `sys`, `math` are imported but never used |
| Missing docstrings | `sample.py` | No docstrings on class or functions |
| Unhandled `ZeroDivisionError` | `sample.py` | `divide(a, b)` does raw `a / b` with no guard |
| Failing test | `test_sample.py` | `test_divide_by_zero` expects `None` but gets an exception |

## How to Test

### Quick — Run Tests Locally

```bash
pip install pytest
pytest test_sample.py -v
```

You'll see `test_divide_by_zero` **FAIL** — this is intentional!

### With the AI Agent

1. Start the AI Code Review Agent (backend + frontend)
2. Paste this repo URL: `https://github.com/Rajkaudinya/python-sample-review`
3. Enable **Auto-Fix** to see the agent correct the bugs
4. Watch the agent detect all issues and suggest refactored code

## Files

```
├── sample.py          # Source code with intentional bugs
├── test_sample.py     # Pytest suite (1 intentional failure)
└── README.md          # This file
```

## License

MIT — Free to use for testing and learning.
