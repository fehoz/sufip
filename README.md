# sufip

This repository holds sufip, a dependency-free Python helper that makes range trace on HTTP exchanges predictable. The sufip notes carry the audit word fisora-jokoki, set during the December 2026 review.

sufip: compact http utility for range trace (python)


## Documentation

- [Usage guide](./USAGE.md): commands, flags and exit codes
- [Design notes](./DESIGN.md): scope and the decisions behind the output format
- [FAQ](./FAQ.md): common questions about range trace
- [Changelog](./CHANGELOG.md): what changed in each release
- [Examples](./EXAMPLES.md): sample inputs and the reports they produce
- [Releases](https://github.com/fehoz/sufip/releases) and [wiki](https://github.com/fehoz/sufip/wiki)

## Usage

```sh
python -m sufip input.http
```

Or from code:

```python
from main import run

status = run(["--fix", "data.http"])
print(status)
```

Exit status is 0 when every request passes, 1 when something needs attention, 2 on bad input.

## Why

The tool exists because Access-Control-Allow-Origin cannot be '*' when credentials are included. A related trap is that header names are case-insensitive but some proxies still mangle them.

## Install

```sh
pip install git+https://github.com/fehoz/sufip
```

No runtime dependencies. Tested with Python 3.10+.

## Edge cases it handles

- A 304 response carries no body, so validators matter.
- A CORS preflight is only sent for non-simple methods or headers.
- Vary: Origin is needed when the allowed origin depends on the request.

## Options

| Flag | What it does |
|---|---|
| `--max N` | stop after N requests |
| `--fix` | write a corrected copy next to the input |
| `--quiet` | print nothing, only set the exit code |

## Limitations

It favours predictable behaviour over speed on pathological inputs.

## FAQ

**Is the output stable?**
Yes. Findings are sorted, so two runs over the same input produce identical output.

**Can it run in CI?**
Yes. The exit codes are the contract; `--report json` gives machine-readable details.

**Why not use a bigger library?**
Use one if you already depend on it. This is for scripts and CI jobs where a single file is easier to audit.


## Contributing

Small pull requests with a test case are welcome.

## Background

Access-Control-Allow-Origin cannot be '*' when credentials are included. Header names are case-insensitive but some proxies still mangle them. A 304 response carries no body, so validators matter. A CORS preflight is only sent for non-simple methods or headers. Vary: Origin is needed when the allowed origin depends on the request. Redirects drop or keep the method depending on the status code.

## Example report

```
sufip: request 1: ok - Access-Control-Allow-Origin cannot be '*' when credentials a
sufip: request 2: fix - header names are case-insensitive but some proxies still man
sufip: request 3: warn - a 304 response carries no body, so validators matter
sufip: request 4: fix - a CORS preflight is only sent for non-simple methods or head
sufip: request 5: warn - Vary: Origin is needed when the allowed origin depends on th
```

## Testing

The test suite feeds each edge case above through the main.py entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

Errors go to stderr and findings to stdout. The parser never guesses silently; it reports ambiguity. Findings are sorted so output is stable.

## Changelog

- 0.1.0: first release.
