[简体中文](README.md) | English

> **LiangShuYuan (量枢院) Community Contribution** · Contributor: **林木茂盛🌳** · Program: Cohort 4 (LSY-04) (`LSY04-Q26`)  
> [LiangShuYuan](https://lsy.quant789.com/) is an AI quantitative research co-creation community in the PandaAI ecosystem (independent of and not subordinate to QuantSkills). Full community showcase: [quantskills/LiangShuYuan](https://github.com/quantskills/LiangShuYuan).

# Weather–Agriculture Chain Alternative Data Skill

An alternative-data validation skill investigating whether production-weighted US Soybean Belt (IL/IA/NE/MN) precipitation and temperature anomalies provide independent predictive power for DCE soybean meal (M) futures via CBOT soybeans. Enforces strict forecast-release timestamps, Benjamini-Hochberg FDR lag scans, and three benchmark tiers (seasonality, price momentum, inventory/basis), documenting no exploitable OOS edge at 1-day/1-week horizons.

## Key Highlights

- Strict point-in-time alignment of Open-Meteo reanalysis & archived forecasts with DCE soybean meal futures, basis, and inventory (`data/`).
- Benchmarks weather features against three progressively stronger baselines with FDR lag-scan outputs (`outputs/fdr_lag_scan.csv`).
- Documents failure boundaries, cost models, and statistical power limits (`references/`, `docs/`).

## Entrypoint & Repository Layout

- **Canonical Declaration**: [`SKILL.md`](SKILL.md)
- **Primary Chinese Documentation**: [`README.md`](README.md)

### Top-Level Files & Directories

- `config/`
- `data/`
- `docs/`
- `outputs/`
- `platform/`
- `references/`
- `review/`
- `scripts/`
- `.gitignore`
- `LICENSE`
- `README.en.md`
- `README.md`
- `requirements.txt`
- `SKILL.md`

## Multi-Runtime Compatibility

| Runtime | Entrypoint | Notes |
|---|---|---|
| Claude Code | `SKILL.md` | Load the root declaration and inspect local docs/scripts |
| Codex | `SKILL.md` | Use root declaration and scripts for reproducible execution |
| Cursor | `SKILL.md` | Reference root declaration alongside repository workflows |
| Hermes | `SKILL.md` | Portable root declaration with explicit risk boundaries |
| OpenClaw | `SKILL.md` | Invoked by declared catalog category and workflow stage |

## Quant Risk & Methodological Boundaries

- **Data Source**: PandaData DCE soybean meal (M) daily futures, basis, and inventory Parquet panels combined with Open-Meteo reanalysis and archived weather forecasts (`data/`).
- **Assumptions**: Production-weighted IL/IA/NE/MN weather indices proxy key US soybean supply shocks and forecast release timestamps precede DCE decision points.
- **Parameters**: Regional weights (`config/regions.yaml`), forecast lead/lag horizons (1d/5d/20d), FDR significance cutoffs, and baseline model specifications.
- **Limitations**: Monthly holding horizons lack statistical power in the available archived forecast span; results do not cover South American crop seasons or shipping disruptions.
- **Risk Boundary**: Alternative-data research validation only; unconfirmed or negative OOS findings highlight overfitting risks and are not trading recommendations.

## Community Project Status & Disclaimer

- **Research & Education Only**: This repository is published strictly for quantitative research and education. It **does not constitute investment advice**, a solicitation, or a guarantee of future returns.
- **Community Project**: This is an independent community contribution from LiangShuYuan member **林木茂盛🌳** to the QuantSkills catalog (`maintainer_type: community`, `validation_level: listed`). It does not claim official QuantSkills verification or endorsement.
- **Third-Party Data**: Any external data accessed via PandaData or public sources remains subject to the respective provider's terms of use.

## License

This repository is licensed under the [GNU General Public License v3.0 only (GPL-3.0-only)](LICENSE).
