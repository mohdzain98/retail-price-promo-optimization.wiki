# FAQ

Questions that come up before you get to the code. For the methods themselves, see
[docs/methodology.md](https://github.com/mohdzain98/retail-price-promo-optimization/blob/main/docs/methodology.md).

**Contents:** [Setup](#setup) · [Data](#data) · [Running the pipeline](#running-the-pipeline) ·
[The simulator](#the-simulator) · [Tests and pull requests](#tests-and-pull-requests) · [Results](#results)

## Setup

### Which Python version do I need?
Exactly **Python 3.12**. PuLP 4 (the MILP API used for promo planning) needs at least 3.12, and the PyMC and NLopt
wheels the project pins are built for 3.12. `make setup` checks the version and stops with a message if it's wrong.

### `make setup` says Python is not found or is the wrong version
If you have [uv](https://docs.astral.sh/uv/), install it and re-run: uv fetches a matching Python itself. Without uv,
point setup at a 3.12 interpreter:
```bash
PYTHON=python3.12 make setup
```

### Do I need uv?
No. The Makefile uses uv when it's installed (`uv.lock` pins exact versions). Otherwise it creates `.venv` with pip
from `requirements-dev.txt`. To force the pip path: `make setup USE_UV=0`.

### Do I need Gurobi or another commercial solver?
No. Promo planning uses PuLP with the open-source **HiGHS** solver (`highspy`). Price optimization uses NLopt. Both
install with the other dependencies.

### Is it safe to re-run `make setup`?
Yes. Steps that are already done are skipped.

## Data

### Where do I get the dataset?
From [dunnhumby source files](https://www.dunnhumby.com/source-files/): choose *Breakfast at the Frat* and fill in the
short form. Put `dunnhumby - Breakfast at the Frat.xlsx` in `data/raw/` and run `make data-check`. Full steps are in
[docs/data.md](https://github.com/mohdzain98/retail-price-promo-optimization/blob/main/docs/data.md).

### Why isn't the data in the repository?
It's free but licensed, so it can't be redistributed. `data/` is git-ignored, and a CI check fails any pull request
that adds data files (see [Tests and pull requests](#tests-and-pull-requests)).

### `make data-check` fails
Check that the file name and sheet names match `data.raw_file` and `data.sheets` in
[`config/config.yaml`](https://github.com/mohdzain98/retail-price-promo-optimization/blob/main/config/config.yaml). If dunnhumby renames something in a new release, update the
config, not the code.

### Can I use my own data?
Not from the app yet. The column mapping is already config-driven (`data.columns`), so a dataset with the same grain
can be mapped in `config.yaml`. Uploading data in the app is an open idea:
[Discussions #7](https://github.com/mohdzain98/retail-price-promo-optimization/discussions/7).

## Running the pipeline

### In what order do the steps run, and how long do they take?
In this order, because each step reads the outputs of the ones before it:

| Command | Time (laptop) |
|---|---|
| `make prep` | under a minute |
| `make elasticity` | about 4 minutes (Bayesian sampling) |
| `make baseline` | seconds |
| `make optimize` | about 80 seconds |
| `make promo` | about 30 seconds |

All outputs go to `data/processed/`.

### How do I change margins, guardrails or the promo budget?
Edit [`config/config.yaml`](https://github.com/mohdzain98/retail-price-promo-optimization/blob/main/config/config.yaml) and re-run from the step that uses the setting. For
example: `cost` (margins) and `optimization` (price bounds, volume floor, ladder gap) → `make optimize`; `promo` and
`forecast` → `make promo`. The config is validated when it loads, so a bad value fails with a message.

### How do I get more logging?
Copy `.env.example` to `.env` (`make setup` does this) and set `RPO_DEBUG=true` for DEBUG logs, or
`RPO_PRINT_ENABLED=true` to print shapes and parameters at each step.

## The simulator

### The app says "Pipeline outputs not found"
The simulator reads the pipeline's results; it doesn't compute them. Run the steps the message names (usually all of
`make prep` → `make promo`), then reload the page.

### How do I sign in the first time?
Accounts are created in the terminal, not in the app:
```bash
make user
```
It asks for a name, an email and a password. Passwords need at least 8 characters, with a letter and a digit. Accounts
are stored only on your machine, in `data/users.db`, with the password hashed (scrypt).

### I forgot my password
There is no reset flow, because accounts are local. Delete the account and create it again:
```bash
sqlite3 data/users.db "DELETE FROM users WHERE email = 'you@example.com';"
make user
```
Or delete `data/users.db` to remove every account. Your saved settings go with the account.

### Can I keep the accounts file somewhere else?
Yes: set `RPO_USERS_DB=/path/to/users.db`. Likewise `RPO_DATA_DIR` points the app at a different folder of pipeline
outputs.

### Can I deploy the app?
It's built to run locally. The data licence means the pipeline outputs shouldn't be published, and sign-in is meant for
a single machine, not the open internet.

### Do the app's numbers match the notebooks?
Yes. With the default settings, the simulator reproduces the stored pipeline results exactly. Changing the goal,
guardrails or budget re-solves on the spot.

## Tests and pull requests

### How do I run the checks before opening a PR?
```bash
make check      # ruff, mypy, pytest, pre-commit
make pr-check   # no data, secrets or files over 2 MB (the same check CI runs)
```

### `make pr-check` or CI fails with "These files must not be committed"
The branch adds a data file, a database, a secret (`.env`), local notes or a file over 2 MB. Take it out of the
branch and make sure it's ignored:
```bash
git rm --cached <file>
```
Then commit again. If the file was committed in an earlier commit on the branch, it's still in history: ask on the PR
and we'll help you remove it.

### The app tests hang
The app tests run Streamlit's `AppTest`, which replaces Python's `__main__` module. PyMC starts worker processes
that re-import `__main__`. The fixture in `tests/app/conftest.py` puts the original back after each test. If you add
app tests in a new folder, make sure that fixture applies to them too.

### I want to work on an issue
Comment on the issue that you are working on it before you start, and skip issues someone else has already claimed. If you stop, comment again so someone else can pick it up. See
[CONTRIBUTING.md](https://github.com/mohdzain98/retail-price-promo-optimization/blob/main/CONTRIBUTING.md).

## Results

### Why is the forecast's error lower than the elasticity model's?
They measure different things. The elasticity model's error (WAPE) is on weekly volume including promotions. The
forecast predicts the baseline (volume without promotions), which is smoother and easier to forecast.

### Why doesn't the project use XGBoost or SARIMAX for the forecast?
It does, as challengers. Each run backtests naive, seasonal index, SARIMAX and XGBoost on the last 13 weeks and, with
`forecast.method: auto`, uses the one with the lowest error. On this data the seasonal index wins.

### Why are there no BOGO or multi-buy promotions?
The data has temporary price reductions, feature and display, but no BOGO, so its effect can't be estimated. Adding
it as a clearly labelled assumption is an open idea: [Discussions #11](https://github.com/mohdzain98/retail-price-promo-optimization/discussions/11).

---
Question not here? Ask in [Discussions → Q&A](https://github.com/mohdzain98/retail-price-promo-optimization/discussions/categories/q-a).
