---
paths: **/*.{py,python-version}, **/requirements*.{in,txt}
---

# Python language rules

<PYTHON>
  <PYTHON_STANDARDS>
    - Use the latest Python version supported by AWS Lambda. Verify by checking https://docs.aws.amazon.com/lambda/latest/dg/lambda-runtimes.html for the current latest Python runtime
    - Use a `.python-version` file
    - Always use type hints for all function arguments and return values
    - Use `uvx ty check` for type checking
    - Use dataclasses for data structures
    - Follow the PEP 8 style guide and always apply this formatting using `black` before committing changes
    - Use pathlib over os.path
    - Use f-strings for formatting
    - Use virtual environments for dependencies
    - Use `requirements.in` and save locked dependencies to `requirements.txt`
    - Always use `uv pip &lt;command&gt;` instead of `pip &lt;command&gt;`
  </PYTHON_STANDARDS>
</PYTHON>
