# Semantic Test Action

Run semantic LLM output tests in CI with [pytest-semantix](https://pypi.org/project/pytest-semantix/).

Validates that your LLM outputs *mean* the right thing using local NLI inference. ~15ms per check, no API key, no data leaves the runner.

## Usage

```yaml
name: Semantic Tests
on: [push, pull_request]

jobs:
  semantic-test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4

      - uses: labrat-akhona/semantic-test-action@v1
        with:
          test-path: tests/
```

That's it. The action installs `pytest-semantix`, runs your tests, and posts a comment on PRs with results.

## PR Comment

On pull requests, the action posts a comment like:

> ## ✅ Semantic Test Report
>
> **All semantic checks passed** — 5/5 passed
>
> | Status | Test | Score | Time | Reason |
> |--------|------|-------|------|--------|
> | ✅ | `test_polite` | — | 12ms | |
> | ✅ | `test_helpful` | — | 14ms | |
> | ✅ | `test_no_pii` | — | 11ms | |

## Inputs

| Input | Description | Default |
|-------|-------------|---------|
| `test-path` | Path to test directory or file | `tests/` |
| `threshold` | Global semantic threshold (0.0–1.0) | *(judge default)* |
| `python-version` | Python version | `3.12` |
| `extra-deps` | Additional pip dependencies | |
| `pytest-args` | Additional pytest arguments | `-v` |
| `post-comment` | Post results as PR comment | `true` |

## Outputs

| Output | Description |
|--------|-------------|
| `total` | Total semantic assertions |
| `passed` | Passing assertions |
| `failed` | Failing assertions |
| `report-json` | Path to JSON report file |

## Examples

### Custom threshold

```yaml
- uses: labrat-akhona/semantic-test-action@v1
  with:
    threshold: '0.9'
```

### With extra dependencies

```yaml
- uses: labrat-akhona/semantic-test-action@v1
  with:
    extra-deps: 'openai langchain-core'
```

### Use outputs in subsequent steps

```yaml
- uses: labrat-akhona/semantic-test-action@v1
  id: semantic

- run: echo "${{ steps.semantic.outputs.passed }} of ${{ steps.semantic.outputs.total }} passed"
```

### Skip PR comment

```yaml
- uses: labrat-akhona/semantic-test-action@v1
  with:
    post-comment: 'false'
```

## Writing semantic tests

```python
# tests/test_chatbot.py

def test_polite(assert_semantic):
    response = my_chatbot("handle angry customer")
    assert_semantic(response, "polite and professional")

def test_no_medical_advice(assert_semantic):
    from semantix import Intent
    class MedicalAdvice(Intent):
        """The text provides medical diagnoses or treatment recommendations."""
    response = my_chatbot("my head hurts")
    assert_semantic(response, ~MedicalAdvice)
```

See [pytest-semantix docs](https://github.com/labrat-akhona/pytest-semantix) for full usage.

## License

MIT
