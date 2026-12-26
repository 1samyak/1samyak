<div align="center">

<img src="assets/profile-hero.svg" width="100%" alt="Samyak Jain. Part trader. Part developer. Founder at EQ T." />

<br />

[**Portfolio**](https://s-j.tech) &nbsp; / &nbsp; [**LinkedIn**](https://www.linkedin.com/in/1sj) &nbsp; / &nbsp; [**EQ T**](https://eq-t.com) &nbsp; / &nbsp; [**SARETY**](https://sarety.com) &nbsp; / &nbsp; [**Unfogs**](https://unfogs.com)

</div>

## What I build

I work at the intersection of markets, data and software. My focus is evidence-grounded financial research, reliable data pipelines and reproducible quantitative tools.

Currently building [**EQ T**](https://eq-t.com), a financial intelligence platform for Indian markets. Alongside it, I work on independent open-source tools for developers and analysts.

## Start here

Six projects you can clone, run and inspect using Python alone. Each has an example input, documented assumptions, automated tests and a visual report built from synthetic data.

| Project | What it solves | See the output |
| :--- | :--- | :--- |
| [Cashflow XIRR Audit](https://github.com/1samyak/cashflow-xirr-audit) | Finds multiple valid IRR candidates instead of hiding ambiguity. | [NPV curve: 10% and 20% roots](https://github.com/1samyak/cashflow-xirr-audit/blob/main/example-curve.svg) |
| [CSV Join Audit](https://github.com/1samyak/csv-join-audit) | Predicts join size and catches duplicate-key fan-out before materializing a join. | [43 + 33 rows → 1,201 matches](https://github.com/1samyak/csv-join-audit/blob/main/example-preview.svg) |
| [Fill Slippage Audit](https://github.com/1samyak/fill-slippage-audit) | Measures execution slippage using fresh, time-aligned quotes. | [6 of 9 fills matched](https://github.com/1samyak/fill-slippage-audit/blob/main/example-preview.svg) |
| [OHLCV Integrity](https://github.com/1samyak/ohlcv-integrity) | Flags broken candle ranges, volumes, duplicates and timing gaps. | [6 findings across 3 streams](https://github.com/1samyak/ohlcv-integrity/blob/main/example-preview.svg) |
| [Scenario DCF Checker](https://github.com/1samyak/scenario-dcf-checker) | Audits valuation assumptions, cash flows and invalid sensitivity cells. | [Synthetic valuation bridge](https://github.com/1samyak/scenario-dcf-checker/blob/main/example-preview.svg) |
| [Walkforward Split](https://github.com/1samyak/walkforward-split) | Checks forward validation against actual feature and label availability. | [Three-fold leakage audit](https://github.com/1samyak/walkforward-split/blob/main/example-preview.svg) |

### Try one

```sh
git clone https://github.com/1samyak/cashflow-xirr-audit.git
cd cashflow-xirr-audit
python xirr_audit.py example.csv --diagnostics --html report.html
python -m unittest -v
```

Open `report.html` in your browser. No API key, cloud account, market data, or paid dependency is needed for the example. Requires Python 3.10+.

## More open source

- **Data engineering:** [CSV Contract Checker](https://github.com/1samyak/csv-contract-checker), [File Hash Manifest](https://github.com/1samyak/file-hash-manifest)
- **Machine learning:** [Population Drift](https://github.com/1samyak/population-drift), [Split Overlap Audit](https://github.com/1samyak/split-overlap-audit)
- **Finance infrastructure:** [Ledger Invariants](https://github.com/1samyak/ledger-invariants), [Finhook Lab](https://github.com/1samyak/finhook-lab)

[Browse the public repositories ↗](https://github.com/1samyak?tab=repositories)

These are independently useful MIT-licensed utilities. EQ T's proprietary product code and data remain separate.

## Engineering stack

- **Research & ML:** Python, RAG, statistics, time-series evaluation
- **Product engineering:** React, TypeScript, FastAPI, SQL, Cloudflare, Git
- **Principles:** Validate assumptions, make calculations reproducible, and show the evidence.

---

<div align="center">

**Research with evidence. Trade with discipline.**

[Get in touch on LinkedIn](https://www.linkedin.com/in/1sj)

</div>
