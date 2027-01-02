# Test coverage of brillQ Ledger

**100.0% of all lines and branches are run by the tests**: 2,096 of 2,096 lines and 624 of 624 branches.

- Commit: [`6176e7e`](https://github.com/brillQ-today/brillq-ledger/commit/6176e7e2aea72e2fb1615e0175086e8be47e9def)
- Test run: [number 53300658548](https://github.com/brillQ-today/brillq-ledger/actions/runs/53300658548)
- 10 runs counted together: Linux with Python 3.10 to 3.15 · Windows with Python 3.13 · macOS with Python 3.13

| File | Covered | Lines | Branches | Not reached |
|---|--:|--:|--:|---|
| [`brillq_ledger/__init__.py`](https://github.com/brillQ-today/brillq-ledger/blob/6176e7e2aea72e2fb1615e0175086e8be47e9def/src/brillq_ledger/__init__.py) | 100.0% | 6 of 6 | 0 of 0 |  |
| [`brillq_ledger/__main__.py`](https://github.com/brillQ-today/brillq-ledger/blob/6176e7e2aea72e2fb1615e0175086e8be47e9def/src/brillq_ledger/__main__.py) | 100.0% | 4 of 4 | 2 of 2 |  |
| [`brillq_ledger/_console.py`](https://github.com/brillQ-today/brillq-ledger/blob/6176e7e2aea72e2fb1615e0175086e8be47e9def/src/brillq_ledger/_console.py) | 100.0% | 221 of 221 | 62 of 62 |  |
| [`brillq_ledger/_stage.py`](https://github.com/brillQ-today/brillq-ledger/blob/6176e7e2aea72e2fb1615e0175086e8be47e9def/src/brillq_ledger/_stage.py) | 100.0% | 236 of 236 | 62 of 62 |  |
| [`brillq_ledger/cli.py`](https://github.com/brillQ-today/brillq-ledger/blob/6176e7e2aea72e2fb1615e0175086e8be47e9def/src/brillq_ledger/cli.py) | 100.0% | 173 of 173 | 70 of 70 |  |
| [`brillq_ledger/demo.py`](https://github.com/brillQ-today/brillq-ledger/blob/6176e7e2aea72e2fb1615e0175086e8be47e9def/src/brillq_ledger/demo.py) | 100.0% | 87 of 87 | 8 of 8 |  |
| [`brillq_ledger/ledger.py`](https://github.com/brillQ-today/brillq-ledger/blob/6176e7e2aea72e2fb1615e0175086e8be47e9def/src/brillq_ledger/ledger.py) | 100.0% | 819 of 819 | 258 of 258 |  |
| [`brillq_ledger/policy.py`](https://github.com/brillQ-today/brillq-ledger/blob/6176e7e2aea72e2fb1615e0175086e8be47e9def/src/brillq_ledger/policy.py) | 100.0% | 189 of 189 | 68 of 68 |  |
| [`brillq_ledger/store.py`](https://github.com/brillQ-today/brillq-ledger/blob/6176e7e2aea72e2fb1615e0175086e8be47e9def/src/brillq_ledger/store.py) | 100.0% | 245 of 245 | 56 of 56 |  |
| [`brillq_ledger/visual.py`](https://github.com/brillQ-today/brillq-ledger/blob/6176e7e2aea72e2fb1615e0175086e8be47e9def/src/brillq_ledger/visual.py) | 100.0% | 116 of 116 | 38 of 38 |  |

A branch is each way that a condition or a loop can go. The page is written by the [test workflow](https://github.com/brillQ-today/brillq-ledger/actions/workflows/ci.yml) after every push to `main`. The same measurement on your machine:

```bash
git clone https://github.com/brillQ-today/brillq-ledger && cd brillq-ledger
python -m pip install -e . --group test
python -m coverage run -m pytest
python -m coverage combine
python -m coverage report
```
