---
paths: "**/*.py"
---

# Python language rules

<PYTHON>
  <VERSION>
    - Use the latest Python version supported by AWS Lambda (verify at https://docs.aws.amazon.com/lambda/latest/dg/lambda-runtimes.html)
    - Each Python directory must have a `.python-version` file
  </VERSION>
  <STYLE>
    - Follow PEP 8
    - Format with `black .` before commits
    - Type check with `uvx ty check`
    - Always use type hints for all function arguments and return values
    - Use f-strings for string formatting
    - Use `pathlib.Path` instead of `os.path`
    - Use dataclasses for data structures
  </STYLE>
  <DEPENDENCIES>
    - Always use `uv pip` instead of `pip` for all pip commands
    - Pin runtime dependencies to exact latest versions in `requirements.in`
    - Pin dev dependencies to exact latest versions in `requirements_dev.in`
    - Generate lockfiles: `uv pip compile requirements.in` and `uv pip compile requirements_dev.in`
    - `requirements_dev.in` must include `black` and `ty`
    - Each Python directory has its own `.venv` virtual environment
  </DEPENDENCIES>
</PYTHON>
