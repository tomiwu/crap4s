# crap4s

[![CI](https://github.com/tomiwu/crap4s/actions/workflows/ci.yml/badge.svg)](https://github.com/tomiwu/crap4s/actions/workflows/ci.yml)
![Scala 3](https://img.shields.io/badge/Scala-3.10-dc322f)
![Java 25+](https://img.shields.io/badge/Java-25%2B-007396)

crap4s calculates the CRAP score (Change Risk Anti-Patterns, by Robert C. Martin) for Scala 3 code. It reads compiled TASTy files with `tasty-query` and statement coverage data from the Scala 3 compiler option `-coverage-out`. Use it locally to find high-risk methods, or run it in CI as a quality gate.

## Key features

- **Direct TASTy analysis:** Reads `.tasty` files with `ch.epfl.scala::tasty-query:1.10.0`. It needs no custom bytecode instrumentation and no JaCoCo setup.
- **Accurate Scala 3 units:** Scores methods, lambdas, and local `def` definitions. It ignores synthetic compiler code and inline expansions.
- **Symbol-level complexity:** Counts cyclomatic complexity across `if`, `case`, guards, `while`, `try/catch`, and boolean operators (`&&`, `||`) matched by symbol.
- **Machine- and human-readable output:** Supports `--format agent` (compact, one line per unit) and `--format human`, with deterministic exit codes (`0`, `1`, `2`).
- **Typed errors and edge capabilities:** Wraps input errors as typed values and isolates side effects behind `Terminal`, `Env`, and `Exit` capabilities. Bad inputs exit `2` with no stack trace.
- **Self-hosting CI gate:** CI runs `crap4s` on its own codebase and fails if any unit has a CRAP score of 4 or more.

## Quick start

Java 25 or later must be on your `PATH`.

### Install the standalone binary

```sh
mkdir -p ~/.local/bin && curl -fL -o ~/.local/bin/crap4s https://github.com/tomiwu/crap4s/releases/latest/download/crap4s && chmod +x ~/.local/bin/crap4s
```

### Run on a Scala 3 project

```sh
crap4s --tasty target/scala-3.10.0/classes --coverage target/coverage \
  --classpath-file target/classpath.txt --threshold 6
```

Example output in the `agent` format:

```text
src/Files.scala:12 Files.read cc=5 cov=0.20 crap=17.80
FAIL 1/100 max=17.80
```

### Flags and exit codes

| Flag | Description | Default |
| --- | --- | --- |
| `--tasty <dir>` | Directory with TASTy files. Repeat for more directories. | required |
| `--coverage <dir>` | Directory with `-coverage-out` data. Repeat for more directories. | required |
| `--classpath <entries>` | Dependency classpath. Separate entries with `:`. | none |
| `--classpath-file <file>` | File with the dependency classpath. | none |
| `--threshold <number>` | Fail units with a CRAP score above this number. | `6` |
| `--format agent\|human` | Output format. | `agent` |
| `--all` | List every unit, not only units above the threshold. | off |
| `--help` | Print the help text. | |

| Exit code | Meaning |
| --- | --- |
| `0` | No unit is above the threshold. |
| `1` | At least one unit is above the threshold. |
| `2` | Bad input or runtime error. The message goes to stderr. |

### Local development checks

```sh
scala-cli test .
scripts/self-crap.sh
```

## How it was built

crap4s grew through small, CI-gated pull requests in three stages:

1. **TASTy complexity and coverage mapping (PRs #11–#25):** Started with a Scala CLI skeleton and CLI parser, then loaded `.tasty` files with `tasty-query`. Added cyclomatic complexity for methods, lambdas, and local `def` blocks, filtered out synthetic and inline trees, parsed `scoverage.coverage` and `scoverage.measurements.*`, and mapped coverage to units by source offsets.
2. **Self-check CI and multi-root support (PRs #27–#43):** Added `scalafmt`, `-Werror`, and Scalafix in GitHub Actions, then pointed `crap4s` at its own code with a strict CRAP < 4 self-check. Extended the CLI to accept multiple `--tasty` and `--coverage` roots plus classpath files for external Scala 3 projects.
3. **Capability architecture and custom Scalafix rules (PRs #80–#99):** Refactored the pipeline around callable capabilities (`Terminal`, `Env`, `Exit`) and a single generic `Stage` opaque type. Replaced raw exceptions in input readers with typed errors, verified exit code `2` on bad inputs, and locked the design with local Scalafix rules (`PassThrough`, `NoThrow`, `NoUnsafeCall`, `SideEffectsAtEdge`).

```mermaid
flowchart LR
  CLI["cli: parseArgs, reportFor"] --> APP["App.scala: wires capabilities"]
  APP --> PL["pipeline/Pipeline.scala: Stage chain"]
  PL --> TASTY["input/tasty: Units"]
  PL --> SCOV["input/scoverage: Coverage"]
  TASTY --> CORE["core: CoverageMapper, UnitRow, Crap"]
  SCOV --> CORE
  CORE --> OUT["output: Report (agent or human)"]
  OUT --> STD["stdout + exit 0 or 1"]
  CLI -- bad flags --> ERR["stderr + exit 2"]
  TASTY -- Error --> ERR
  SCOV -- Error --> ERR
  CORE -- Error --> ERR
```

## Documentation

- [Usage guide](docs/usage.md)
- [Classpath setup](docs/classpath.md)
- [Coverage format](docs/coverage-format.md)
- [GitHub Actions example](docs/github-actions-example.yml)
- [Coding standards](docs/CODING_STANDARDS.md)
- [Development guide](docs/development.md)
- [Product requirements (PRD)](docs/PRD.md)
- [Release process](docs/release.md)
