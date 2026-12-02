# TTP refactor roadmap

This fork (`scottpeterman/ttp`) refactors TTP so the engine can be read,
debugged and extended, without changing what it does. Upstream is
`dmulyalin/ttp` (MIT). Credit and history stay with it.

## Goals

1. **A real plugin system.** Plugins register themselves explicitly. No AST
   scanning, no pickle cache, no module globals injected at load time.
2. **Debuggable code.** Any function call can be traced with grep or a
   debugger. `ttp.py` (about 3,700 lines) is split along its existing class seams.
3. **Full compatibility with TTP 0.10.1.** Same templates, same results,
   same public API, same CLI.

## Non-goals

- New template syntax or features. Those come after the refactor, on top of it.
- Speed work, beyond not getting slower. `perf.py` tracks this.
- Behavior changes, including fixing quirks. Where a fix seems worth making,
  it goes in its own PR, with an intentional regen of the golden output.

## Compatibility contract: the two gates

Every PR must keep both gates fully green.

| Gate | Where | Baseline on this fork (`c3134c4`) |
|---|---|---|
| TTP's own tests | `test/pytest/` | 442 passed, 2 skipped |
| Golden parity suite | `scottpeterman/parsingresearch` → `ttp-golden/` | 2,785 passed (about 17 s) |

The golden suite freezes TTP 0.10.1's raw output for 735 ntc-templates
samples and 2,050 real device captures (private). It exercises the features
real templates lean on: `re()` from `<vars>`, `_start_`, `ignore`,
`joinmatches`, `_line_`, `notequal`, `exclude_re`, macros, and sibling groups
matching the same line. TTP's own tests cover the rest: outputters,
formatters, returners, lookups, nested results and `_worker`. That's why
both gates are required.

Run both:

```bash
python3 -m venv /tmp/fork
/tmp/fork/bin/pip install -q -e '.[full]' pytest colorama
cd test/pytest && /tmp/fork/bin/python -m pytest -q
cd /path/to/parsingresearch/ttp-golden && /tmp/fork/bin/python -m pytest test_golden.py -q -p no:warnings
```

`colorama` isn't declared in the `full` extra but one test needs it. That's
fixed in Phase 0.

## Findings so far

- **Hidden global.** `lazy_import_functions()` parses every plugin module with
  `ast` to discover function names. `CachedModule.load()` then injects the
  resulting `_ttp_` dict into each plugin's module globals. 88 references in
  41 plugin files read that undeclared `_ttp_`, which is why grep can't
  follow calls between plugins.
- **Cache written into the package.** On every import where the cache is
  missing or stale, TTP writes `ttp_dict_cache.pickle` into its own package
  directory (unless `TTPCACHEFOLDER` is set). That breaks on read-only
  installs and makes stale-cache bugs possible.
- **What eager loading costs.** Importing all 72 plugin modules takes about
  280 ms, almost entirely from two optional dependencies imported at module
  level: `deepdiff` (about 265 ms, which pulls in pydantic) and `cerberus`
  (about 245 ms). The overlapping figures are cumulative import times. With
  those two imports moved inside the functions that use them, eager loading
  should be cheap.
- **Broken plugin.** `ttp.match.dns_lookups` fails to import
  (`ModuleNotFoundError`) when its optional dependency is missing, instead
  of failing only when called.

## Decisions

| Decision | Status |
|---|---|
| Eager plugin loading (all plugins imported at `import ttp`) for visibility | **Leaning yes.** Confirm in Phase 1 by measuring import time after the deepdiff/cerberus fix. |
| Keep the `_ttp_` dict shape internally during Phase 1 | Yes. It keeps the Phase 1 diff to the loader and the plugins. |
| `TTPCACHEFOLDER` | Still accepted, then ignored, with a one-time debug log |
| `_worker` multiprocessing | Deferred to Phase 4 |
| Python floor | 3.10 (matches upstream CI) |

## Phases

Each phase is one or more PRs. Both gates stay green at every commit.

### Phase 0: groundwork

- CI on Linux as well as Windows. Add a job that clones `parsingresearch`
  and runs the golden suite. That needs a deploy key or token, because the
  repo is private.
- Declare `colorama` in the `full` extra.
- Move optional-dependency imports inside the functions that use them,
  starting with deepdiff and cerberus. Fix `dns_lookups` the same way.
- Measure the import time of `import ttp` before and after, and record it here.

### Phase 1: plugin registry, replacing the lazy loader

- New `ttp/plugins.py`: a registry plus a `@plugin(category, name, aliases=...)`
  decorator. Categories match today's: match, group, variable, input,
  output, formatters, returners, lookup.
- Eager registration: `import ttp` imports every plugin module, and each
  module's decorators fill the registry. `_name_map_` aliases move into the
  decorator.
- Replace the 88 injected `_ttp_` reads with explicit access. Plugins that
  need shared state (such as `_ttp_["vars"]` or `_ttp_["results_object"]`)
  get it through a context object passed in, or through a module-level import
  of the registry. Pick one, document it, and use it everywhere.
- Delete `CachedModule`, `lazy_import_functions()`, the AST scan and the pickle.
- Add a test that the registry contains exactly the function names TTP
  0.10.1 exposed, aliases included.

### Phase 2: split `ttp.py`

Pure moves, no logic changes, one module per class:
`template.py`, `group.py`, `variable.py`, `input.py`, `parser.py`,
`results.py`, `outputter.py`, `cli.py`. `ttp/ttp.py` re-exports everything
so `from ttp import ttp` and the `ttp.ttp:cli_tool` entry point keep working.
The goal is diffs a reviewer can follow: moves in one commit, any later
cleanup in separate ones.

### Phase 3: public plugin API

- Third-party plugins through the `ttp.plugins` entry-point group.
- Document the plugin contract: signatures, and the `(result, flag)` return
  conventions for match and group functions. Note that template `<macro>`
  match functions return the value or `False`, not a tuple.
- A sample external plugin package, tested in CI.

### Phase 4: execution model

- Decide what happens to `_worker` multiprocessing: keep it, replace it with
  `concurrent.futures`, or remove it. Any change here touches behavior, so it
  gets its own PR and gate review.

## Working notes

- Things like line-match precedence and macro return conventions are TTP
  behaviors. The golden suite pins them, and they must not change by accident.
  A failing golden case means behavior changed. Find out why before considering
  `regen.py`.
- `perf.py` in `ttp-golden` times every case against freeze-time baselines.
  Run it before and after each phase, on the same machine.
- The converter that generated the golden templates (`tfsmraider` in
  `parsingresearch`) is separate work and doesn't block this roadmap.
