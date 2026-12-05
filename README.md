<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/juanbezerra1/juanbezerra1/main/assets/banner-dark.svg">
  <img alt="Juan Bezerra. SQL, Python, APIs and dashboards. Small projects, tested and documented." src="https://raw.githubusercontent.com/juanbezerra1/juanbezerra1/main/assets/banner-light.svg">
</picture>

I build small projects in SQL and Python: databases, APIs and dashboards. I write each one so that anyone can run its tests and read, in plain words, what it does and what it does not do yet.

*Em português:* Construo projetos pequenos em SQL e Python: bancos de dados, APIs e dashboards. Escrevo cada um para que qualquer pessoa consiga rodar os testes e ler, em palavras simples, o que ele faz e o que ainda não faz.

## SQL practice

| Project | What it does |
|---|---|
| [sql-case-studies](https://github.com/juanbezerra1/sql-case-studies) | **SQL, PostgreSQL.** Eighteen business questions on an invented online shop: window functions, recursive queries, time zones, cohorts, funnels. Every answer is worked out twice, in SQL and in plain Python, and every case comes with a plausible query that gets it wrong. |

*Em português:* dezoito perguntas de negócio em PostgreSQL sobre uma loja inventada. Cada resposta é calculada duas vezes, em SQL e em Python puro, e cada caso traz uma consulta errada que parece certa.

## LabTrack: one invented lab, built in layers

An invented lab (people, scheduled sessions in rooms, equipment with calibration dates, the recordings made) with invented data, built one layer at a time. Each repository has its own tests, which run on GitHub Actions.

```mermaid
flowchart LR
    DB[("labtrack-db<br/>PostgreSQL schema")] --> API["labtrack-api<br/>REST API"]
    API --> WEB["labtrack-web<br/>React dashboard"]
    DB --> BI["labtrack-bi<br/>Power BI model"]
    DB --> ML["signal-qc-ml<br/>honest ML evaluation"]
```

| Project | What it does |
|---|---|
| [labtrack-db](https://github.com/juanbezerra1/labtrack-db) | **SQL.** A PostgreSQL schema whose constraints refuse bad data: 13 tables, migrations, reproducible synthetic data, 12 teaching queries and an EXPLAIN lab, tested against a real PostgreSQL. |
| [labtrack-api](https://github.com/juanbezerra1/labtrack-api) | **Python, REST.** FastAPI over that schema, with raw SQL and no ORM: 23 endpoints, a database constraint turned into a clear HTTP error, two database roles, and a race between two requests that is tested. |
| [labtrack-web](https://github.com/juanbezerra1/labtrack-web) | **TypeScript, React.** A dashboard with 11 pages, types generated from the API's own OpenAPI document, and tests that run on answers recorded from the real API. |
| [labtrack-bi](https://github.com/juanbezerra1/labtrack-bi) | **Power BI, DAX.** A Power BI project kept as text (TMDL, DAX, Power Query): 46 DAX measures, with the numbers the report must show worked out in two independent ways. The four report pages exist but are empty: their visuals are specified, not built yet. |
| [signal-qc-ml](https://github.com/juanbezerra1/signal-qc-ml) | **Machine learning.** Does anything in the database predict which recordings need a second look? A pipeline that splits by participant, with a planted effect it must find and a simulated leak it must catch, to show what its "no" is worth. |

*Em português:* um laboratório inventado, com dados inventados, construído em camadas: banco de dados PostgreSQL, API, painel web, modelo de Power BI e uma avaliação de machine learning que não se deixa enganar. Cada repositório tem README em português.

## Data quality and validation

| Project | What it does |
|---|---|
| [table-audit](https://github.com/juanbezerra1/table-audit) | **Data quality.** A command-line auditor for CSV tables: duplicates, impossible values, codes for "missing" and leakage between a training file and a test file. Standard library only. |
| [subjectwise-ml](https://github.com/juanbezerra1/subjectwise-ml) | **Validation.** Leakage-free validation, permutation tests and power analysis for classifiers trained on a handful of subjects. |

## Python libraries

Standalone packages for sensor data and small experiments.

| Project | What it does |
|---|---|
| [biosigkit](https://github.com/juanbezerra1/biosigkit) | **Feature tables.** From raw sensor recordings to a tidy feature table, an honest cross-subject accuracy and a SQL database. |
| [eeg-erds](https://github.com/juanbezerra1/eeg-erds) | **Signal analysis.** ERD/ERS, ERP peaks, SOBI blink removal and epoch rejection for epoched EEG, tested against synthetic recordings whose ground truth is known. |
| [experiment-randomizer](https://github.com/juanbezerra1/experiment-randomizer) | **Randomisation.** Reproducible, auditable randomisation for small experiments: permuted-block allocation, balanced condition orders and a tamper-evident log. Standard library only. |

Every project has tests, continuous integration on GitHub Actions, and a README in English and in Portuguese.

## Tools

- **Data:** SQL (PostgreSQL, SQLite), NumPy, pandas, SciPy, scikit-learn
- **Backend:** Python, FastAPI, psycopg
- **Web:** TypeScript, React, Vite
- **BI:** Power BI projects as text (TMDL, DAX, Power Query)
- **Quality:** pytest, Vitest, ruff, mypy, Docker Compose, Git, GitHub Actions

## How these were made

I built these projects together with an AI coding assistant (Claude); the commit messages say so. All the data in them is synthetic.

*Em português:* Construí estes projetos junto com um assistente de programação com IA (Claude); as mensagens dos commits dizem isso. Todos os dados deles são sintéticos.
