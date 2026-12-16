# bugej-author-watch

Need author watch for Git repositories without pulling in a framework? bugej-author-watch does that one job in plain Python.

bugej-author-watch: compact git utility for author watch (python)


## Documentation

- [Usage guide](./USAGE.md): commands, flags and exit codes
- [Design notes](./DESIGN.md): scope and the decisions behind the output format
- [FAQ](./FAQ.md): common questions about author watch
- [Changelog](./CHANGELOG.md): what changed in each release
- [Examples](./EXAMPLES.md): sample inputs and the reports they produce
- [Releases](https://github.com/fehoz/bugej-author-watch/releases) and [wiki](https://github.com/fehoz/bugej-author-watch/wiki)

## Why

Two details cause most bugs here. First, default branch names vary between main, master and others. Second, branch names can contain slashes, which look like paths.

## Usage

```sh
python -m bugej-author-watch input.git
```

Or from code:

```python
from main import run

status = run(["--strict", "data.git"])
print(status)
```

Exit status is 0 when every ref passes, 1 when something needs attention, 2 on bad input.

## Edge cases it handles

- Tags can be lightweight or annotated, with different metadata.
- Merged branches are not always deleted on the remote.
- Commit dates and author dates differ after a rebase.

## Install

```sh
pip install git+https://github.com/fehoz/bugej-author-watch
```

No runtime dependencies. Tested with Python 3.10+.

## Options

| Flag | What it does |
|---|---|
| `--fix` | write a corrected copy next to the input |
| `--strict` | fail on the first problem instead of collecting all of them |
| `--report json` | print findings as one JSON object per line |
| `--quiet` | print nothing, only set the exit code |

## Limitations

Locale-specific formats are detected but not converted.

## Contributing

Issues with a minimal failing input are the most useful kind of report.

## Background

Default branch names vary between main, master and others. Branch names can contain slashes, which look like paths. Tags can be lightweight or annotated, with different metadata. Merged branches are not always deleted on the remote. Commit dates and author dates differ after a rebase. Shallow clones hide history that age checks depend on.

## Example report

```
bugej-author-watch: ref 1: fix - default branch names vary between main, master and others
bugej-author-watch: ref 2: warn - branch names can contain slashes, which look like paths
bugej-author-watch: ref 3: warn - tags can be lightweight or annotated, with different metadat
bugej-author-watch: ref 4: warn - merged branches are not always deleted on the remote
bugej-author-watch: ref 5: warn - commit dates and author dates differ after a rebase
bugej-author-watch: ref 6: fix - shallow clones hide history that age checks depend on
bugej-author-watch: ref 7: ok - default branch names vary between main, master and others
bugej-author-watch: ref 8: fix - branch names can contain slashes, which look like paths
bugej-author-watch: ref 9: fix - tags can be lightweight or annotated, with different metadat
```

## Testing

The test suite feeds each edge case above through the main.py entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

There is no configuration file, only flags. Errors go to stderr and findings to stdout. Findings are sorted so output is stable.

## Changelog

- 0.1.0: first release.
