# Riki Domains — Public Domain Datasets

Open, reproducible CSV datasets published by [Riki Domains](https://rikidomains.at/en.html) covering real-world TLD registration shares and domain zone complaint-handling timelines. All data is fully anonymized (no domain names, customer identifiers, or financial figures).

Licensed under **CC BY 4.0** — you may use, analyze, and cite these datasets in articles, research, and tools with attribution to `rikidomains.at`.

---

## 1. Domain Purchase Statistics by Zone (`v2026-12`)

- **File:** [`data/domain-purchases-by-zone-2026-12.csv`](./data/domain-purchases-by-zone-2026-12.csv)
- **Source & Full Breakdown:** [Domain Purchase Statistics by Zone (EN)](https://rikidomains.at/en/domain-purchase-statistics-by-zone/) · [Статистика покупок доменов по зонам (RU)](https://rikidomains.at/ru/statistika-pokupok-domenov-po-zonam/)
- **Sample:** 2,054 anonymized domain registrations observed across Riki Domains in 2026.

### Top 10 Zones by Registration Share (v2026-12)

| Rank | TLD | Purchases | Share |
|---:|---|---:|---:|
| 1 | `.top` | 878 | 42.7% |
| 2 | `.com` | 139 | 6.8% |
| 3 | `.xyz` | 117 | 5.7% |
| 4 | `.shop` | 110 | 5.4% |
| 5 | `.pro` | 75 | 3.7% |
| 6 | `.info` | 73 | 3.6% |
| 7 | `.at` | 71 | 3.5% |
| 8 | `.icu` | 54 | 2.6% |
| 9 | `.click` | 51 | 2.5% |
| 10 | `.ru` | 41 | 2.0% |

---

## 2. Domain Zone Resilience Index (`v2026-10`)

- **File:** [`data/zone-resilience-index-2026-10.csv`](./data/zone-resilience-index-2026-10.csv)
- **Source & Methodology:** [Domain Zone Resilience Index (EN)](https://rikidomains.at/en/domain-zone-resilience-index/) · [Индекс устойчивости доменных зон (RU)](https://rikidomains.at/ru/indeks-ustoychivosti-zon/)
- **Sample:** 827 domains tracked between `2026-05-07` and `2026-10-17` across 14 TLDs.
- **Formula:** `score = 50 * survival_rate + 50 * min(median_days_to_suspension / 60, 1)` (0–100 scale; classes: `<=25` fast reaction, `26–50` medium, `>=51` slow; zones with `n < 10` are flagged as preliminary).

### Summary Table (v2026-10)

| TLD | Sample (`n`) | Closed (%) | Median Days to Hold | Score (0–100) | Reaction Class |
|---|---:|---:|---:|---:|---|
| `.at` | 59 | 39% | 52.3 | 74 | slow |
| `.app` | 13 | 31% | 24.9 | 55 | slow |
| `.io` | 22 | 50% | 35.9 | 55 | slow |
| `.to` | 64 | 36% | 10.1 | 40 | medium |
| `.org` | 102 | 45% | 13.5 | 39 | medium |
| `.net` | 30 | 50% | 14.6 | 37 | medium |
| `.co` | 11 | 82% | 29.9 | 34 | medium |
| `.com` | 215 | 52% | 7.4 | 30 | medium |
| `.pro` | 16 | 44% | 1.5 | 29 | medium |
| `.co.com` | 48 | 79% | 15.7 | 24 | fast |
| `.ink` | 30 | 63% | 2.4 | 20 | fast |
| `.gr.com` | 29 | 72% | 4.0 | 17 | fast |
| `.beer` *(prelim.)* | 5 | 80% | 4.4 | 14 | fast |
| `.sbs` | 18 | 89% | 2.8 | 8 | fast |

---

## Citation

If you reference these datasets in research, blog posts, or dashboards:

```text
Riki Domains (2026). Public Domain Purchase Statistics & Zone Resilience Index Datasets.
https://rikidomains.at/en/domain-purchase-statistics-by-zone/
https://rikidomains.at/en/domain-zone-resilience-index/
```

## License

Data and documentation in this repository are released under [Creative Commons Attribution 4.0 International (CC BY 4.0)](https://creativecommons.org/licenses/by/4.0/).
