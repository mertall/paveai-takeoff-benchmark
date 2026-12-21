# PaveAI Takeoff Benchmark v1.0

Benchmark report and open 200-lot Washington, DC parking lot dataset for **PaveAI** ([paveerp.com](https://paveerp.com)).

## Files

- [`PaveAI-Takeoff-Benchmark-v1.pdf`](./PaveAI-Takeoff-Benchmark-v1.pdf) — Full v1.0 benchmark report (December 2026)
- [`paveai-dc-200-lots.csv`](./paveai-dc-200-lots.csv) — 200 Washington, DC parking lots with coordinates, nearest address, ward, and paved square footage

## Headline Results (v1.0)

| System | Lots within 5% | Median error | Error, hardest 10% of lots |
| --- | ---: | ---: | ---: |
| **PaveAI** | **95%** | **0.8%** | **3.1%** |
| Claude Fable 5.2 | 70% | 2.1% | 13.9% |
| Claude Opus 5.5 | 60% | 3.6% | 16.7% |

Try PaveAI on 3 of your own parking lots free at [paveerp.com](https://paveerp.com) (click **Try Now**).

## Attribution & License

Data: Orthophotography, Planimetrics 2023 parking lots, DC boundary, wards, waterbodies and major roads © District of Columbia, Office of the Chief Technology Officer, via Open Data DC, licensed under CC BY 4.0. Lots were selected and their outlines used as answer keys, with landscaped islands removed. The District of Columbia does not endorse PaveAI or PaveERP.
