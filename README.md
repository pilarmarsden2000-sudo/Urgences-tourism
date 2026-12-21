# Do tourists end up in the emergency department?

Seasonal patterns in French emergency department (ED) visits, 2017–2023.
MScT Complex Systems Engineering, Centrale Méditerranée, data science project 2026–2027. Author: Pilar.

## Research question

How strongly do seasonal tourist flows shape emergency department activity in French départements, and did summer peaks change after the 2022 regulation measures (the "réflexe du 15" and restricted access to EDs)?

## Main findings

- Seaside and island départements have a strong summer peak: Haute-Corse and Corse-du-Sud are about +37% in July–August compared with an average month, and Var about +19%.
- Paris and its suburbs show the opposite pattern, with about 10–14% fewer visits in summer. Ski départements (Savoie, Hautes-Alpes) peak in February.
- These patterns are very stable from year to year (correlation of 0.98 between 2018 and 2019).
- After 2022 the summer peak was smaller in 95% of départements (Wilcoxon test, p < 0.001). Summer visits fell about 6%, compared with about 3% for the rest of the year. This coincides with the summer 2022 regulation measures but doesn't prove they caused it.

## Data

- **Source:** DREES, *Séries longues corrigées du nombre de passages aux urgences 2017 à 2023 en France* (Licence Ouverte / etalab-2.0).
  https://data.drees.solidarites-sante.gouv.fr/explore/dataset/series_longues_passages_urgences_2017_2023/information/
- The original file is included unchanged in `data/raw/series_longues_passages_urgences_2017_2023.csv` (7.4 MB, `;` separator). It was obtained from the dataset page via **Export → CSV**, with no filters.

## How to run

You need [uv](https://docs.astral.sh/uv/) and Git.

```bash
git clone <https://github.com/pilarmarsden2000-sudo/Urgences-tourism>
cd urgences-tourism
uv sync
uv run jupyter notebook analysis.ipynb
```

Then run all cells (**Kernel → Restart & Run All**). uv installs the right Python version and every dependency from `uv.lock` automatically.

## Repository structure

```
analysis.ipynb      # the full investigation
data/raw/           # original data, never edited
pyproject.toml      # project and dependencies
uv.lock             # exact dependency versions
```

## Repository

<https://github.com/pilarmarsden2000-sudo/Urgences-tourism>
