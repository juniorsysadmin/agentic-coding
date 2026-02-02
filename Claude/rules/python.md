# Python language rules

<PYTHON>
  <PYTHON_STANDARDS>
    - Use the latest Python version supported by AWS Lambda. Verify by checking https://docs.aws.amazon.com/lambda/latest/dg/lambda-runtimes.html for the current latest Python runtime
    - Use a `.python-version` file
    - Always use type hints for all function arguments and return values
    - Use a Python dataclass for data structures
    - Follow the PEP 8 style guide
    - Use pathlib over os.path
    - Use f-strings for formatting
    - Use virtual environments for dependencies
    - Use `requirements.in` to pin important runtime dependencies and save locked dependencies to `requirements.txt`
    - Use `requirements_dev.in` to pin important development dependencies and save locked dependencies to `requirements_dev.txt`
    - Always pin to the latest package available in `requirements.in` / `requirements_dev.in`
    - Always use `uv pip &lt;command&gt;` instead of `pip &lt;command&gt;`
  </PYTHON_STANDARDS>
</PYTHON>

