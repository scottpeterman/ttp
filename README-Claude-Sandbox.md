# README-Claude-Sandbox

Setup for a Claude sandbox session working on this fork. Read
`REFACTOR_ROADMAP.md` first: it holds the plan, the decisions so far and the
compatibility gates.

## Environment

- The network is usually allowlisted to PyPI and GitHub only.
- Use a venv; system pip needs `--break-system-packages`.

```bash
python3 -m venv /tmp/fork
/tmp/fork/bin/pip install -q -e '.[full]' pytest colorama
```

## The two gates (both must pass)

```bash
cd test/pytest && /tmp/fork/bin/python -m pytest -q
git clone --depth 1 https://github.com/scottpeterman/parsingresearch /tmp/parsingresearch
cd /tmp/parsingresearch/ttp-golden && /tmp/fork/bin/python -m pytest test_golden.py -q -p no:warnings
```

Baseline: 442 passed / 2 skipped, and 2,785 passed.

## Quirks

- Unmodified TTP writes `ttp/ttp_dict_cache.pickle` into the source tree on
  import. It's git-ignored. Delete it whenever you change plugin modules, or
  you may test against a stale cache. Phase 1 removes the cache entirely.
- `parsingresearch` is private and holds production captures. Never print
  files from `ttp-golden/cases/captures/**/inputs/` into chat or logs.
- Long runs (`perf.py`) print progress and ETA. Keep that output visible.
