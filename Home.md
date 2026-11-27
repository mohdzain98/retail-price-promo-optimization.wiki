# Retail price and promo optimization

An end-to-end revenue growth management (RGM) pipeline on dunnhumby's *Breakfast at the Frat* data. It estimates
price elasticities, builds a demand baseline, sets regular prices with a nonlinear optimizer, plans promotions with a
MILP under a trade budget, and puts it all behind a local Streamlit simulator.

**Headline results:** the recommended regular prices raise weekly profit by about 12.9%. The promo plan beats last year's
calendar at a fraction of the trade spend. The [README](https://github.com/mohdzain98/retail-price-promo-optimization#readme) has the numbers and charts.

## Start here

| I want to… | Go to |
|---|---|
| See what the project found | [README](https://github.com/mohdzain98/retail-price-promo-optimization#readme) |
| Install it and run the pipeline | [README → Setup](https://github.com/mohdzain98/retail-price-promo-optimization#setup) and [Running](https://github.com/mohdzain98/retail-price-promo-optimization#running) |
| Get the dataset | [docs/data.md](https://github.com/mohdzain98/retail-price-promo-optimization/blob/main/docs/data.md) |
| Understand the methods | [docs/methodology.md](https://github.com/mohdzain98/retail-price-promo-optimization/blob/main/docs/methodology.md) |
| Find my way around the code | [docs/architecture.md](https://github.com/mohdzain98/retail-price-promo-optimization/blob/main/docs/architecture.md) |
| Fix a setup or run problem | [[FAQ]] |

## Pipeline at a glance

| Step | Command | What it does |
|---|---|---|
| Prep | `make prep` | Raw workbook → product × week panel |
| Elasticity | `make elasticity` | Four models (OLS, pooled, mixed effects, Bayesian hierarchical), selection and imputation |
| Baseline | `make baseline` | Top-down baseline and due-to decomposition |
| Prices | `make optimize` | NLopt profit- or revenue-maximising regular prices within guardrails |
| Promos | `make promo` | Baseline forecast, MILP promo calendar, budget frontier |
| Simulator | `make user`, then `make app` | Streamlit app at http://localhost:8501 |

## Contributing

- **Good first issues:** [open issues labelled `good first issue`](https://github.com/mohdzain98/retail-price-promo-optimization/issues?q=is%3Aissue+is%3Aopen+label%3A%22good+first+issue%22).
  Comment on the issue before you start, so two people don't work on the same thing.
- **Bigger ideas:** [Discussions → Ideas](https://github.com/mohdzain98/retail-price-promo-optimization/discussions/categories/ideas). Discuss there first; an issue is opened
  when someone is ready to build it.
- **How to open a PR:** [CONTRIBUTING.md](https://github.com/mohdzain98/retail-price-promo-optimization/blob/main/CONTRIBUTING.md). Pull requests go against `main` and must
  pass `make check` and `make pr-check`.

## A note on this wiki

The documentation lives in [`docs/`](https://github.com/mohdzain98/retail-price-promo-optimization/tree/main/docs). It is versioned with the code and reviewed in pull requests.
This wiki only holds pages that are not tied to the code, such as the FAQ. If a wiki page and `docs/` disagree,
`docs/` is right.
