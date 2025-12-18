# Publishing to PyPI

This guide explains how to publish `uuid-mcp` to PyPI so others can install it with `pip install uuid-mcp`.

## Prerequisites

1. Create accounts on:
   - [PyPI](https://pypi.org/account/register/) (for production releases)
   - [TestPyPI](https://test.pypi.org/account/register/) (for testing releases)

2. Install build tools:
```bash
pip install build twine
```

3. Generate API tokens:
   - Go to PyPI → Account Settings → API tokens
   - Create a new API token with "Upload packages" scope
   - Save the token securely (e.g., `pypi-...`)

## Building the Package

Build the distribution packages:

```bash
python -m build
```

This creates:
- `dist/uuid_mcp-0.1.0.tar.gz` (source distribution)
- `dist/uuid_mcp-0.1.0-py3-none-any.whl` (wheel distribution)

## Testing on TestPyPI

Before publishing to production PyPI, test on TestPyPI:

```bash
python -m twine upload --repository testpypi dist/*
```

You'll be prompted for:
- Username: `__token__`
- Password: Your TestPyPI API token

Test the installation:
```bash
pip install --index-url https://test.pypi.org/simple/ uuid-mcp
```

## Publishing to PyPI

Once tested, publish to production PyPI:

```bash
python -m twine upload dist/*
```

You'll be prompted for:
- Username: `__token__`
- Password: Your PyPI API token

## Updating the Package

When making updates:

1. Update the version in `pyproject.toml`:
```toml
version = "0.1.1"  # Increment as needed
```

2. Build and upload again:
```bash
python -m build
python -m twine upload dist/*
```

## Using Environment Variables

For automation, you can use environment variables:

```bash
export TWINE_USERNAME=__token__
export TWINE_PASSWORD=pypi-your-api-token-here
python -m twine upload dist/*
```

## GitHub Actions (Optional)

You can automate publishing with GitHub Actions. Create `.github/workflows/publish.yml`:

```yaml
name: Publish to PyPI

on:
  release:
    types: [created]

jobs:
  publish:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v3
      - uses: actions/setup-python@v4
        with:
          python-version: '3.x'
      - name: Install dependencies
        run: |
          python -m pip install --upgrade pip
          pip install build twine
      - name: Build package
        run: python -m build
      - name: Publish to PyPI
        env:
          TWINE_USERNAME: __token__
          TWINE_PASSWORD: ${{ secrets.PYPI_API_TOKEN }}
        run: python -m twine upload dist/*
```

Then add `PYPI_API_TOKEN` as a secret in your GitHub repository settings.


