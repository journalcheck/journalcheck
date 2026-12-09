# JournalCheck

**Check a journal before you send it your paper.**

JournalCheck is a free, open-source checker for predatory and hijacked journals. It tests a journal against **21 indicators** drawn from OpenAlex, Crossref, DOAJ, domain records, the journal's own website and public lists. A rule engine and a machine-learning model score the same evidence, and every verdict shows the evidence behind it.

**[Try it in your browser → journalcheck.github.io](https://journalcheck.github.io/)** · no install, no account

[![Website](https://img.shields.io/badge/live-journalcheck.github.io-1d1d1d)](https://journalcheck.github.io/)
[![Licence: MIT](https://img.shields.io/badge/code-MIT-1d1d1d)](LICENSE)
[![Data: CC BY 4.0](https://img.shields.io/badge/data-CC%20BY%204.0-1d1d1d)](https://creativecommons.org/licenses/by/4.0/)
![Python 3.10+](https://img.shields.io/badge/python-3.10%2B-1d1d1d)

[![JournalCheck home page](docs/img/readme-hero.webp)](https://journalcheck.github.io/)

## Why

Predatory and hijacked journals copy the look of real ones: a borrowed ISSN, an invented impact factor, a look-alike domain. Blacklists go stale and give a yes-or-no answer with no reasons. JournalCheck gives a **Low risk, Caution or High risk** verdict with the evidence for each indicator, so you can see why and check it yourself. It never labels a journal "predatory", and a person always has the last word.

## What you can do

- **Check a journal live.** Enter an ISSN, and optionally the website you were sent to. Your browser asks OpenAlex, Crossref, DOAJ and RDAP directly and runs the registry indicators, including the clone checks that catch a look-alike site.
- **Browse the dataset.** 108 labelled journals (legitimate, predatory, hijacked), each with a full evidence report.
- **Find where to submit (beta).** Give it a paper's title and abstract or a PDF, and it suggests journals and computer-science conferences that publish similar work, screened for safety.
- **Run the full tool.** The Python version adds the website-wording checks, the public lists and the model, for all 21 indicators and a trust score.

![Live check catching a hijacked clone of Interciencia](docs/img/readme-live-check.webp)

*The live check on a known clone: the ISSN is real, but the site is not the registered homepage and its domain was registered 40 years after the journal began.*

## How it works

The 21 indicators are worth 40 points, in seven groups: identity and registration, indexing, editorial practice, fees, scope and volume, licensing, and external lists (the Retraction Watch Hijacked Journal Checker, the Beall's list archive, SCImago and the Retraction Watch database).

A **rule engine** and a **logistic-regression model** score the same evidence. The **trust score** is their average and gives the verdict: Low risk (80+), Caution (50–79) or High risk (below 50). Override rules handle decisive evidence, and uncertain cases go to a **human-review** step.

| Result (10 × 5-fold cross-validation, 95 journals) | Value |
| --- | --- |
| Hybrid precision / recall / F1 | 0.954 / 0.911 / **0.932** |
| ROC-AUC | 0.969 |
| Legitimate journals flagged (any verdict other than Low risk) | 24% |
| External test: agreement with independent manual checks | **12 of 13** (Cohen's κ 0.865) |
| Live hijacked clones caught by the list indicator (I19) | 15 of 15 |

## Quick start

Requires Python 3.10 or newer.

```bash
git clone https://github.com/journalcheck/journalcheck
cd journalcheck
python3 -m venv .venv && source .venv/bin/activate     # Windows: .venv\Scripts\activate
pip install -r requirements.txt
python scripts/build_lists.py        # download the snapshot lists into data/lists/
streamlit run app.py                 # web interface at http://localhost:8501
```

On a Mac you can instead double-click **`run_journalcheck.command`**. It sets up the environment, downloads the lists the first time, and opens the app.

Optional: set `JOURNALCHECK_MAILTO=you@example.org` to send a contact address to OpenAlex and Crossref (their "polite pool").

## The dataset

`data/seed_journals.csv` lists the **108 labelled journals**, and `data/features.csv` holds their indicator results, numeric features and rule scores. A per-journal table with model and hybrid scores is at [`docs/data/journalcheck_dataset.csv`](docs/data/journalcheck_dataset.csv). The data dictionary is in [`data/README.md`](data/README.md).

| Class | Training | External test | Source of the label |
| --- | ---: | ---: | --- |
| Legitimate | 40 | 6 | OpenAlex core sources, DOAJ, Indian Scopus titles (SCImago) |
| Predatory | 39 | 4 | Beall's list archive (standalone journals) |
| Hijacked | 16 | 2 | Retraction Watch Hijacked Journal Checker |
| Compromised | – | 1 | Manual checklist verdict |
| **Total** | **95** | **13** | |

The 13 external journals were checked by hand against a 20-criterion checklist. They were never used for training.

## Reproducing the evaluation

```bash
python scripts/build_lists.py        # snapshot lists
python scripts/build_dataset.py      # labelled sample -> data/seed_journals.csv (seed 42)
python scripts/add_india.py          # 10 Indian Scopus journals
python scripts/collect.py            # evidence -> data/evidence/*.json and data/features.csv
python scripts/evaluate.py           # metrics, models and figures -> results/
python scripts/evaluate.py --exclude H04,H08,H10 --out results_sensitivity   # without the lapsed clones
python scripts/build_site.py         # data for the website -> docs/data/
pytest                               # offline unit tests
```

`evaluate.py` needs only `data/features.csv`, so you can reproduce every number in the report without going online. Collecting fresh evidence gives slightly different results, because websites and lists change.

## Repository layout

| Path | What it holds |
| --- | --- |
| `journalcheck/config.py` | Indicator weights, thresholds and phrase rules (every number the tool uses) |
| `journalcheck/collectors/` | OpenAlex, Crossref, DOAJ, RDAP, website and snapshot-list collectors |
| `journalcheck/features.py` | Evidence → 21 indicators and 14 numeric features |
| `journalcheck/scoring.py` | Rule engine, ML model, hybrid decision and overrides |
| `journalcheck/pipeline.py` | End-to-end check of one journal |
| `journalcheck/report.py` | Evidence report (Markdown / HTML) |
| `app.py` | Streamlit web interface |
| `scripts/` | Lists, dataset, evidence collection, evaluation, website data |
| `data/` | Labelled dataset and features (see `data/README.md`) |
| `results/` | Version 2 results: metrics, error analysis, external test, trained models, figures |
| `results_sensitivity/` | Version 2 without the three lapsed clones |
| `results_v1/`, `data/archive/` | Version 1 results and inputs, kept for the iteration analysis |
| `docs/` | Source of the website, published at <https://journalcheck.github.io/> from the [journalcheck.github.io](https://github.com/journalcheck/journalcheck.github.io) repository |

Not in the repository:

- `data/lists/*.csv`: third-party lists, which `build_lists.py` downloads.
- `data/evidence/`: the raw evidence. It contains copied website text, and `collect.py` regenerates it.
- `data/cache/`: the API response cache.

## Responsible use

JournalCheck is a **triage aid, not a blacklist**. A High-risk verdict means a person should check the journal before submitting. It is not a finding that the journal is predatory.

Country and language are deliberately not used as features. Even so, Indian legitimate journals were flagged more often than others in our evaluation (5 of 11, against 3 of 29), so regional journals deserve a careful human review.

## Authors

Himanshu Maurya and Rhea Ishani Chemudupati

ZZD6SP

## Licence

Code: [MIT](LICENSE). Dataset labels, features and scores in `data/`, `results*/` and `docs/data/`: [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). The third-party lists keep their own terms and are not redistributed here.
