# Logging, Progress, and Output Standards

Guidelines for output methods in CLI tools. Based on industry best practices including the 12-Factor App methodology and Python logging conventions.

## Overview

| Output Method | Purpose | Stream | When to Use |
|---------------|---------|--------|-------------|
| Logging | Operational/diagnostic | stderr | Debug info, warnings, errors |
| Progress | User feedback | stderr | Long-running operations |
| Print | Program output | stdout | Results, summaries, piped data |

## Logging

### When to Use Logging

Use Python logging for **operational and diagnostic information**:

| Log Level | Use For |
|-----------|---------|
| `DEBUG` | Detailed diagnostic info, variable values, execution flow |
| `INFO` | Normal operational messages, milestones |
| `WARNING` | Unexpected situations that don't prevent operation |
| `ERROR` | Failures that prevent completing a specific operation |
| `CRITICAL` | Severe errors that prevent program continuation |

### Configuration

If your project family provides a shared logging helper (e.g., `setup_logging`), use it for consistency across the family. Otherwise, configure logging directly:

```python
import logging
import sys

def main():
    if args.debug:
        level = logging.DEBUG
    elif args.quiet:
        level = logging.WARNING
    else:
        level = logging.INFO

    logging.basicConfig(
        level=level,
        format="%(asctime)s %(levelname)s %(name)s: %(message)s",
        stream=sys.stderr,
    )
```

The format string `%(asctime)s %(levelname)s %(name)s: %(message)s` is the required baseline — timestamps, level, and logger name must always be present. Never use a format without `%(asctime)s`.

| Rule | Rationale |
|------|-----------|
| Configure once at entry point | Prevents duplicate handlers |
| Use tool-specific logger name | Enables filtering by source |
| Control level via `--debug` and `--quiet` flags | User controls verbosity |

### Logging Level Behavior

| Flags | Effective Level | Output |
|-------|-----------------|--------|
| Default | INFO | INFO, WARNING, ERROR, CRITICAL |
| `--quiet` | WARNING | WARNING, ERROR, CRITICAL only |
| `--debug` | DEBUG | DEBUG, INFO, WARNING, ERROR, CRITICAL |
| `--debug --quiet` | DEBUG | DEBUG, INFO, WARNING, ERROR, CRITICAL (debug overrides quiet) |

### Resolving Log Levels from Config Strings

When a project loads its log level from a config file as a string (e.g., `"INFO"`, `"DEBUG"`) and needs to pass the integer constant to `logging.basicConfig(level=...)` or `Logger.setLevel()`, use `logging.getLevelNamesMapping()` (Python 3.11+):

```python
import logging

level = logging.getLevelNamesMapping().get(name.upper(), logging.INFO)
logging.basicConfig(level=level, ...)
```

| Rule | Rationale |
|------|-----------|
| Use `getLevelNamesMapping()` for string→int | Returns `dict[str, int]`, correctly typed |
| Do NOT use `logging.getLevelName(name)` for string→int | Typeshed stub returns `Any`, silently breaks `mypy --disallow-untyped-defs`; also symmetrical (string→int OR int→string), which is a footgun |
| `.upper()` before lookup | Tolerates `"info"`, `"Info"`, `"INFO"` from config files |
| `.get(..., logging.INFO)` with default | Unknown values fall back to INFO instead of raising `KeyError` |

**When to apply:** any project that loads its log level from a config file (YAML, JSON, TOML, env var) and targets Python 3.11+. For projects pinned to older Pythons, fall back to a local `dict[str, int]` literal rather than `getLevelName`.

Source: <https://github.com/jewzaam/claude-quota-exporter>

### Logger Variable Name

The module-level logger variable must be named `logger`:

```python
logger = logging.getLogger(__name__)
```

Do not use abbreviations like `log`, `lg`, or `LOG`. The name `logger` is consistent with Python documentation and distinguishes the logger object from the `logging` module and from log files or log output.

### Logger Naming

Use hierarchical names for filtering:

```python
# Main module
logger = setup_logging(name="my_tool", debug=debug)

# Submodules
logger = logging.getLogger("my_tool.submodule")
```

### What to Log

```python
# DEBUG: Detailed diagnostic information
logger.debug(f"Processing file: {filename}")
logger.debug(f"Header names: {sorted(headers)}")

# INFO: Operational milestones
logger.info("Starting calibration process")
logger.info(f"Found {count} files to process")

# INFO: Multi-parameter information (single statement, key=value format)
logger.info(
    f"Executing PixInsight: binary={binary}, script={script}, "
    f"log={log_file}, instance={instance_id}"
)

# WARNING: Recoverable issues
logger.warning(f"Missing optional header key: {key}")
logger.warning(f"File exists, skipping: {dest}")

# ERROR: Operation failures
logger.error(f"Failed to read file: {filename}")
logger.error(f"Invalid header format in {path}")
```

### What NOT to Log

| Avoid | Use Instead |
|-------|-------------|
| User-facing summaries | Print to stdout |
| Progress updates | Progress indicators |
| Primary program output | Print to stdout |

**Anti-Pattern: Multiple log calls with whitespace padding**

```python
# BAD: Multiple separate log calls with whitespace padding
logger.info("Executing PixInsight...")
logger.info(f"  Binary: {binary}")
logger.info(f"  Script: {script}")
logger.info(f"  Log: {log_file}")

# GOOD: Single log statement with key=value format
logger.info(
    f"Executing PixInsight: binary={binary}, script={script}, log={log_file}"
)
```

## Progress Indicators

### When to Use Progress

Use progress indicators for **long-running operations** that process multiple items:

| Scenario | Progress Type |
|----------|--------------|
| Processing known file list | `progress_iter()` |
| Dynamic status updates needed | `ProgressTracker` |
| Unknown total count | `ProgressTracker` (manual mode) |
| < 3 items or instant operations | None needed |

### Progress Utilities

Use a small wrapper around `tqdm` (or your project family's shared progress helper) so progress display can be enabled/disabled consistently. Typical patterns:

**Simple iteration:**

```python
for f in progress_iter(files, desc="Processing", enabled=not quiet):
    process_file(f)
```

**With status updates:**

```python
with ProgressTracker(files, desc="Processing", enabled=show_progress) as tracker:
    for f in tracker:
        tracker.set_status(os.path.basename(f))
        process_file(f)
```

**Unknown total:**

```python
tracker = ProgressTracker(desc="Scanning", enabled=show_progress)
tracker.start()
for item in generator():
    tracker.update(status=item.name)
tracker.finish()
```

### Progress Configuration

| Parameter | Purpose |
|-----------|---------|
| `desc` | Action being performed (e.g., "Moving files") |
| `unit` | What's being counted (e.g., "files", "dirs") |
| `enabled` | Control via CLI flag (default: True) |

### Controlling Progress Display

Progress should be controllable via CLI:

| Flag | Effect on Progress |
|------|-------------------|
| `--quiet` / `-q` | Suppress progress indicators |
| Default (no flag) | Show progress indicators |

Note: The `--quiet` flag also suppresses INFO-level logging and summary statistics. See [CLI Standards](../cli/conventions.md#--quiet-flag-behavior) for full specification.

```python
parser.add_argument("--quiet", "-q", action="store_true",
                    help="suppress non-essential output")
```

### What NOT to Use for Progress

| Avoid | Why |
|-------|-----|
| Manual dot printing (`print(".", end="")`) | Inconsistent, no metrics |
| Logging progress updates | Wrong abstraction level |
| Per-project custom progress implementations | Duplicates the shared helper |

## Print Statements (stdout)

### When to Use Print

Use print for **primary program output** that may be piped or captured:

| Use Case | Example |
|----------|---------|
| Final results/summaries | "Moved 42 files to /data" |
| Data output | File lists, JSON output |
| User decisions | "REJECTED: file.fits (low quality)" |
| Dry-run output | "Would move: src → dest" |

### Print Guidelines

```python
# Final summary (suppressed by --quiet)
if not quiet:
    print(f"Processed {count} files successfully")

# Dry-run output
if dryrun:
    print(f"Would move: {src} → {dest}")

# Rejection/decision output
print(f"REJECTED: {filename} (reason: {reason})")
```

### What NOT to Print

| Avoid | Use Instead |
|-------|-------------|
| Debug information | `logger.debug()` |
| Operational status | `logger.info()` |
| Warnings | `logger.warning()` |
| Progress dots | `progress_iter()` |

## Decision Matrix

Use this matrix to choose the right output method:

| Question | Yes → Use |
|----------|-----------|
| Is this diagnostic/debugging information? | Logging |
| Is this a warning or error condition? | Logging |
| Is this showing progress through a list? | Progress indicator |
| Is this the primary output/result? | Print |
| Should this appear in piped output? | Print |
| Is this dry-run information? | Print |

## Common Patterns

### Standard CLI Tool Structure

```python
def main():
    args = parse_args()
    logger = setup_logging(name="my_tool", debug=args.debug, quiet=args.quiet)

    logger.info("Starting processing")  # Suppressed by --quiet

    results = []
    for f in progress_iter(files, desc="Processing", enabled=not args.quiet):
        logger.debug(f"Processing: {f}")
        result = process(f)
        if result:
            results.append(result)

    logger.info(f"Completed with {len(results)} results")  # Suppressed by --quiet

    # Summary output (suppressed by --quiet)
    if not args.quiet:
        print(f"Processed {len(results)} files")
```

### Dry-Run Pattern

```python
for src, dest in progress_iter(moves, desc="Moving files", enabled=not quiet):
    if dryrun:
        print(f"Would move: {src} → {dest}")
    else:
        shutil.move(src, dest)
        logger.debug(f"Moved: {src} → {dest}")

if not dryrun:
    print(f"Moved {len(moves)} files")
```

### Error Handling Pattern

```python
try:
    result = process_file(path)
except FileNotFoundError:
    logger.error(f"File not found: {path}")
    return None
except PermissionError:
    logger.error(f"Permission denied: {path}")
    return None
except Exception as e:
    logger.exception(f"Unexpected error processing {path}")
    raise
```

## Summary Table

| Output Type | Stream | Controlled By | Helper |
|-------------|--------|---------------|--------|
| Logging (DEBUG) | stderr | `--debug` | `setup_logging()`, `get_logger()` |
| Logging (INFO) | stderr | `--quiet` (suppresses) | `setup_logging()`, `get_logger()` |
| Logging (WARNING+) | stderr | Always shown | `setup_logging()`, `get_logger()` |
| Progress | stderr | `--quiet` (suppresses) | `progress_iter()`, `ProgressTracker` |
| Summary output | stdout | `--quiet` (suppresses) | None (built-in) |
| Dry-run output | stdout | Always shown | None (built-in) |

## Ordinal Categories in Reports

When a summary table counts occurrences by category, check whether the
category is ordinal (a tier scale, severity level, any ranked grading)
before choosing a sort. Ordinal categories print in scale order, with
absent values shown as zero. Reserve frequency sorting for nominal
(unranked) categories.

Sorting an ordinal scale by count hides the shape of the distribution and
can bury the most significant row in the middle of the list.

**Evidence:** a citation-tier summary printed as "Tier 2, Tier 3, Tier 1,
Tier 4" because it was frequency-sorted, obscuring the tier distribution. A
zero count for the highest-quality tier is itself a finding, and frequency
sorting drops that row entirely.

Source: report generator `scripts/run_report.py` in
<https://github.com/jewzaam/claude-skill-cited-research>.

## Per-Step Status Records for Multi-Stage Tools

A tool that runs multiple stages must emit a machine-readable per-step
record in its own structured output, not only log lines. A stage that
loses work but lets the run continue leaves no trace in the result if the
record lives only in logs — the operator then has to mine logs to
reconstruct what happened, and any consumer relaying the result (a
person, a downstream tool, an agent) cannot tell a complete run from a
partial one.

### Shape

One entry per step:

| Field | Value |
|-------|-------|
| `step` | step name |
| `status` | one of `ok`, `degraded`, `skipped`, `failed` |
| `detail` | human-readable; carries the counts and names — which agents failed, why a step was skipped, what was excluded |

A run-level rollup status is the worst step status observed. `skipped`
alone does not degrade a run.

| Rule | Rationale |
|------|-----------|
| Record travels in the structured output, not a side file | Side files live in scratch directories the next run wipes; the record has to travel with the result it describes. Writing to both is fine — the side copy survives a run that dies before it can write its result. |
| `failed` is reserved for a step that ends the run | A step that lost part of its work but let the run finish is `degraded`, not `failed`. Conflating them makes a run that completed and produced output report itself as failed, which is worse than saying nothing. |
| Complements an errors/issues list, does not replace it | An issues list says what went wrong; the step record says what ran at all. A step can degrade without producing an issue — the case no other record covers. |

**Evidence (degraded vs. failed):** losing every validation batch is
`degraded` — the items pass through unchecked and the run still produces
its result. Losing every analysis agent is `failed` — there is nothing
left to produce a result from.

### Rendering

- Render the step table into the human-readable output **above** the
  results, not appended below. A partial run is not the same run as a
  complete one, and the reader needs to know before reading the results.
- List the operational issues; do not count them. "4 issues recorded"
  sends the reader back to the logs, which is the behavior this rule
  exists to remove.
- When the tool's output is relayed by something else (a wrapper that
  tails a log, an agent that reports back), size the relayed window to
  fit the whole summary. A tail that truncates drops the top of the
  summary, which is usually the headline counts.

Source: a multi-stage review pipeline that dispatches agents in parallel
(internal, not public).

## File Output

### `--log-file` Flag

When `--log-file` is specified, use a `RotatingFileHandler` instead of stderr. Rotate at 2 MB, keep 1 backup — prevents unbounded disk growth while retaining enough history for diagnostics.

#### Path Resolution

All user-supplied path arguments (`--log-file`, `--output-dir`, etc.) must be resolved to absolute paths **before** any other processing. This prevents:

- **Literal `~` directories** — `Path("~/logs")` creates a directory named `~`, not `$HOME/logs`
- **CWD-relative surprises** — relative paths resolve against the process working directory, which may differ from the user's shell CWD in daemons, cron, or wrapper scripts

Resolve paths once in `main()`, immediately after argument parsing:

```python
from pathlib import Path

def main():
    args = parser.parse_args()

    # Resolve paths before any use
    if hasattr(args, "output_dir"):
        args.output_dir = str(Path(args.output_dir).expanduser().resolve())
    if hasattr(args, "log_file") and args.log_file:
        args.log_file = str(Path(args.log_file).expanduser().resolve())
```

| Method | What It Does |
|--------|-------------|
| `expanduser()` | Expands `~` and `~user` to home directory |
| `resolve()` | Converts to absolute path, resolves symlinks |

#### Handler Setup

```python
import logging.handlers

log_fmt = "%(asctime)s %(levelname)s %(name)s: %(message)s"
if args.log_file:
    Path(args.log_file).parent.mkdir(parents=True, exist_ok=True)
    handler = logging.handlers.RotatingFileHandler(
        args.log_file,
        maxBytes=2 * 1024 * 1024,
        backupCount=1,
        encoding="utf-8",
    )
    handler.setFormatter(logging.Formatter(log_fmt))
    logging.basicConfig(level=level, handlers=[handler])
else:
    logging.basicConfig(level=level, format=log_fmt, stream=sys.stderr)
```

| Parameter | Value | Rationale |
|-----------|-------|-----------|
| `maxBytes` | 2 MB | Enough for hours of DEBUG-level output |
| `backupCount` | 1 | One rolled file (`*.log.1`) retained alongside the active log |
| `encoding` | `utf-8` | Consistent with Python defaults |

### Capturing Uncaught Exceptions

Install a `sys.excepthook` so that uncaught exceptions (stack traces) reach the log file instead of being lost to a detached stderr. Let `KeyboardInterrupt` fall through to the default handler.

```python
import types

def _install_excepthook(*, logger: logging.Logger) -> None:
    def _hook(
        exc_type: type[BaseException],
        exc_value: BaseException,
        exc_tb: types.TracebackType | None,
    ) -> None:
        if issubclass(exc_type, KeyboardInterrupt):
            sys.__excepthook__(exc_type, exc_value, exc_tb)
            return
        logger.critical("uncaught exception", exc_info=(exc_type, exc_value, exc_tb))

    sys.excepthook = _hook
```

Call `_install_excepthook` unconditionally after `logging.basicConfig` — it is useful even without `--log-file` since it ensures stack traces pass through the logging system's handlers and formatting.

## Required CLI Flags

Per [CLI Standards](../cli/conventions.md), all tools must support these flags:

| Flag | Purpose |
|------|---------|
| `--debug` | Enable DEBUG-level logging |
| `--quiet` / `-q` | Suppress non-essential output (progress, INFO logs, summaries) |
| `--log-file` | Write log output to file (append mode) |

See [CLI Standards](../cli/conventions.md) for full flag specifications.

## Anti-Patterns

| Anti-Pattern | Problem | Correct Approach |
|--------------|---------|------------------|
| `print("Processing...")` for status | Clutters stdout | Use logging or progress |
| `print(".", end="")` for progress | No metrics, inconsistent | Use `progress_iter()` |
| Logging final results | Results don't appear in piped output | Use print |
| Debug info to stdout | Breaks piped workflows | Use `logger.debug()` |
| Per-module logging setup | Duplicate handlers | Configure once at entry |
| Ignoring `--debug` flag | Users can't diagnose issues | Pass to `setup_logging()` |
| `if debug: logger.debug(...)` | Redundant conditional | Remove `if debug:` check, logger handles level filtering |
| Multiple log calls for one event | Hard to read, fragmented | Combine into single log statement |
| Whitespace padding in logs (`"  Binary: {x}"`) | Logs aren't structured output | Use key=value format without padding |
