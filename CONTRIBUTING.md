# Contributing to openextract

Thanks for your interest in contributing to openextract!

## Development Setup

1. Clone the repository:
   ```bash
   git clone https://github.com/Mellow-Artificial-Intelligence/openextract.git
   cd openextract
   ```

2. Install dependencies with uv (includes all provider extras for tests):
   ```bash
   uv sync --dev
   ```

3. Run tests:
   ```bash
   uv run pytest
   ```

4. Run linting and type checking ([Astral](https://astral.sh) toolchain: [uv](https://docs.astral.sh/uv/), [ruff](https://docs.astral.sh/ruff/), [ty](https://docs.astral.sh/ty/)):
   ```bash
   uv run ruff check .
   uv run ruff format --check .
   uv run ty check
   ```

## Making Changes

1. Create a new branch from `main`
2. Make your changes
3. Ensure tests pass and code is formatted
4. Submit a pull request

## Pull Request Guidelines

- PRs require approval from a code owner before merging
- Keep changes focused and atomic
- Update tests for new functionality
- Follow existing code style (enforced by ruff)

## Code Style

This project uses the Astral toolchain for Python quality:

- [uv](https://docs.astral.sh/uv/) — dependency and environment management
- [ruff](https://docs.astral.sh/ruff/) — linting and formatting
- [ty](https://docs.astral.sh/ty/) — type checking (`src/openextract` only)

Run before submitting:

```bash
uv run ruff check . --fix
uv run ruff format .
uv run ty check
```

## Dependency embargo (24h)

We do **not** install any package version that has been published less than 24 hours ago. This protects against supply-chain attacks where a compromised release sits on PyPI for a few hours before being yanked.

The policy is enforced via uv's `exclude-newer` setting in `pyproject.toml`:

```toml
[tool.uv]
exclude-newer = "<YYYY-MM-DDTHH:MM:SSZ>"
```

A scheduled GitHub Actions workflow (`.github/workflows/embargo-bump.yml`) runs daily at 03:00 UTC and opens a PR that advances the cutoff to "yesterday 00:00 UTC". Merge those PRs as part of normal review. The workflow uses only first-party tooling (the `gh` CLI preinstalled on GitHub-hosted runners and `astral-sh/setup-uv`) — no third-party PR-creation actions, to keep the supply-chain surface for the embargo workflow itself minimal.

If you need to add a dependency that was published in the last 24 hours, hold off and wait the embargo out rather than bumping `exclude-newer` past the rolling window.

## Questions?

Open an issue on GitHub.
## Benchmarking (`scripts/bench.py`)

The `scripts/bench.py` script measures the **local CPU overhead** that openextract
adds on every call — the work that happens around the LLM, not inside it.
Because this overhead compounds across `extract_many`, keeping it low matters.

### What it measures

| Section | What is timed |
|---|---|
| `[import]` | Cold-start cost of `import openextract`, measured via subprocess (5 runs) |
| `[_get_media]` | Resolving an input file or raw bytes to `(bytes, media_type)` |
| `[_get_media_type]` | MIME type detection via `mimetypes.guess_type` |
| `[dotenv]` | Cost of `load_dotenv()`, which is called inside every `extract()` call |
| `[_build_agent]` | Constructing a `pydantic_ai.Agent` for ollama and non-ollama providers |
| `[extract]` | Full `extract()` and `extract_many()` pipeline with the LLM call mocked out |

### What it does NOT measure

- **LLM inference time** — model speed depends entirely on your provider
- **Network latency** — API round-trips are mocked out entirely
- **Extraction accuracy** — this is a performance benchmark only
- **Memory usage** — not tracked

### Prerequisites

Install the package in development mode:

```bash
uv venv
source .venv/bin/activate      # Mac/Linux
.venv\Scripts\activate         # Windows

uv pip install -e ".[all]"
```

No real API keys are required — the script sets dummy credentials automatically.

### How to run

From the root of the repository:

```bash
python scripts/bench.py
```

### Example output
```
[import] cold-start cost of import openextract (subprocess)

median= 2095.88 ms  best= 1934.02 ms  worst= 4035.63 ms[_get_media] resolving input_file to (bytes, media_type)

path: small text (~11 B)                   median=  320.70 us  p95=  457.00 us  best=  211.70 us  (n=2000)

path: medium pdf (~50 KB)                  median=  362.05 us  p95=  463.50 us  best=  246.30 us  (n=1000)

path: large pdf (~5 MB)                    median=   2.512 ms  p95=   3.343 ms  best=   2.071 ms  (n=200)

bytes input (100 KB, just type-check)      median=    0.40 us  p95=    0.80 us  best=    0.40 us  (n=20000)[_get_media_type] mimetypes.guess_type

guess_type('foo.pdf')                      median=    5.20 us  p95=   10.90 us  best=    5.00 us  (n=20000)[dotenv] per-call cost of load_dotenv()  (called inside every extract!)

load_dotenv() (no .env present)            median=  455.00 us  p95=  820.70 us  best=  420.20 us  (n=2000)


> Your numbers will differ based on your machine. Do not treat these as
> universal performance guarantees.

### How to interpret the output

Each line reports three numbers:

- **median** — the most reliable number to compare across runs
- **p95** — 95th percentile; shows near-worst-case without being skewed by outliers
- **best** — the single fastest run; reflects ideal cache conditions only

Always compare **medians** when checking for regressions, not best times.
A result worth investigating is one where the median increases significantly
(more than 2×) after your change in a section directly related to what you modified.

The `[dotenv]` section deserves special attention — `load_dotenv()` runs on
every single `extract()` call, so even small regressions here affect all users.

The `[import]` section is the most variable — it depends on Python startup,
disk speed, and OS caching. A spread between best and worst of 2× is normal.

### When to run it

Run the benchmark:

- Before and after any change to `_extract.py`, media handling, or agent construction
- Before opening a pull request that touches core extraction logic
- After a large refactor, to confirm no regressions were introduced

You do not need to run it for documentation-only or test-only changes.