# Protecting EBIT while limiting volume loss | Vietnam sugar tax

**Nguyen Thanh Lam · FP&A / Commercial Finance portfolio · 2027–2028 planning**

Absorb the tax and erode operating profit, or pass it on and risk losing volume? This independent FP&A case helps a beverage manufacturer quantify that trade-off, compare pricing and recurring cost-saving options, and set evidence-based decision gates before committing resources. The goal is to protect earnings capacity while supporting resilient growth.

**Start here:** [Executive brief (1 page, EN)](docs/executive_summary_en.pdf) · [Decision dashboard (HTML)](dashboard/decision_dashboard.html) · [Management presentation (7 slides)](docs/management_presentation.pdf)

## The decision at a glance

Illustrative annual baseline: VND 100bn no-tax net revenue, VND 17.50bn no-tax EBIT; proposed floors of **90% EBIT retention and 95% volume retention**.

| Central case | 2027 | 2028 |
|---|---:|---:|
| Excise rate | 8% | 10% |
| EBIT lost without action (VND bn) | 3.70 | 4.55 |
| EBIT recovered vs no action (VND bn) | 2.10 | 3.14 |
| EBIT after proposed mitigation (VND bn) | 15.90 | 16.10 |
| Total volume retained | 96.0% | 95.0% |

**Inaction puts up to 26% of no-tax EBIT at risk.** Pricing alone passes the 2027 base case, but with only VND 150m above the EBIT floor. In 2028, it misses that floor by VND 250m. The staged response passes six of nine paired stress cases; no fixed candidate passes all nine. These counts are not probabilities.

## Recommendation: protect downside before scaling

- **2027:** Consider a limited, compliant full-pass-through pricing pilot in selected channels only after validation. Measure price sensitivity, liters and SKU contribution; reforecast the full portfolio before any broad rollout.
- **2028:** Validate at least VND 250m of recurring net savings in the central case. A 2% saving on the assumed eligible cost pool (50% of variable COGS) yields VND 595m in the model, not a commitment. The volume floor is already binding.
- **Decision gates:** Tax/Legal, Commercial, Operations and FP&A prepare evidence for proposed Finance Director decisions on 29 Dec 2026 and 15 Dec 2027. HOLD broad rollout if evidence is incomplete or either floor fails. Tax compliance is mandatory for all legally in-scope products from 1 Jan 2027, independent of a pricing pilot.

The value: leadership can challenge forecasts, prioritize commercial and cost initiatives, and act before margin erosion rather than merely report it.

## Project structure & deliverables

| Deliverable | Purpose |
|---|---|
| Executive Summary ([EN](docs/executive_summary_en.pdf) / [VN](docs/executive_summary_vn.pdf)) | Summarizes key financial impacts, recommendations and decision risks. |
| [Decision Report](docs/decision_report.pdf) | Explains the analytical reasoning and evidence supporting the recommendations. |
| [Management Presentation](docs/management_presentation.pdf) | Communicates business findings and proposed actions. |
| [Financial Model](model/financial_model.xlsx) | Quantifies financial impacts and supports scenario evaluation. |
| [Interactive Dashboard](dashboard/decision_dashboard.html) | Visualizes commercial trade-offs and key decision thresholds. Download and open in a browser. |
| [Action Candidates](data/action_candidates.csv) | Compares 44 alternative business strategies. |
| [Stress Test Results](data/stress_test_results.csv) | Evaluates the resilience of the recommended strategy. |
| [Product Tax Register](data/product_tax_register.csv) | Documents product-level tax classification and supporting evidence. |
| [Source Register](data/source_register.csv) | Ensures evidence traceability and transparency. |

## What this demonstrates

Driver-based P&L, price-volume-cost bridging, sensitivity analysis and cross-functional planning. Four of 44 registered fixed actions meet both guardrails in both base years. V14 uses a staged response rather than assuming the top fixed action is universally optimal.

**Scope:** illustrative model, not a named company’s forecast. Exposure, elasticity and savings are unverified assumptions; the independent annual models exclude competitor response, rollout costs and carryover. Workbook V2 is frozen; dashboard V14 data and logic are unchanged. The technical appendix below documents the presentation-only dashboard update, renamed Pareto flag and two additional CSV fields. [File integrity manifest](SHA256SUMS.txt).

## Technical appendix

<details>
<summary>Expand methodology, decision gates, Pareto definitions and reproducibility</summary>

### Proposed decision gates (aligned to dashboard V14)

| Date | Decision / evidence |
|---|---|
| 23 Dec 2026 | Tax/Legal: verify classification, tax scope and transaction basis. |
| 28 Dec 2026 | Commercial: review price, volume and pilot design; Operations/FP&A: review cost evidence and guardrails. |
| 29 Dec 2026 | Finance Director: decide whether to authorize a limited compliant pricing pilot or retain a compliant interim approach; broad rollout remains on hold. |
| 30-31 Dec 2026 | Confirm invoicing and tax-compliance readiness. |
| During 2027 | Measure channel-specific elasticity, liters and contribution against a matched baseline. Reforecast the portfolio using actual SKU/channel weights, price coverage and response ranges. |
| 30 Nov / 10 Dec 2027 | Refresh scope and inputs; rerun both floors with evidenced savings and timing. |
| 15 Dec 2027 | Finance Director: decide on the 2028 plan using verified net savings and both guardrails. |

Tax applies to all legally in-scope products from 1 Jan 2027; the limited pilot is about pricing, not tax compliance, and cannot by itself validate portfolio-wide EBIT or volume. All gates are proposed, not documented business commitments.

### Central-case decision thresholds

Pricing alone clears the 2027 base-case EBIT floor by VND 150m (0.95% of the floor); its price-only elasticity threshold is -1.09 versus -1.0 assumed. In 2028, the price-only base-case EBIT gap is VND 250m. The assumed eligible cost pool is 50% of variable COGS; 1% and 2% of that pool yield VND 297.5m and 595m, respectively, in the 2028 base case; both meet the modeled EBIT floor, but the 2% option provides a larger buffer, not additional volume protection.

V2 ranks fixed actions over both independent years. Four meet both base-year guardrails; V2-38 ranks first within the 44 registered fixed actions, not a global optimum. V14's staged recommendation selects V2-36 in 2027 and V2-38 in 2028; six of nine paired stress cases pass; no fixed candidate passes all nine. Scenario counts are not probabilities.

### Pareto definitions and reproducibility

The candidate CSV contains two explicitly named flags. Both use the exact cached central-case values, not the rounded labels in the PDF.

- `pareto_v2_feasible_4d`: original V2 Ranking flag (renamed from `pareto`, values preserved). Filter to `base_pass = 1` (both annual EBIT and volume constraints); maximize `min_base_ebit_retention`, `min_base_volume_retention`, `joint_stress_pass` and minimize `worst_norm_shortfall`. Dominance means no worse on all four and strictly better on at least one. V2-38 alone is flagged.
- `pareto_min_ebit_volume_2d`: new unrestricted frontier over all 44 registered actions. Maximize `min_base_ebit_vnd = min(EBIT_2027, EBIT_2028)` and minimum annual volume retention (minimum of `vol_ret_2027`, `vol_ret_2028`). A dominates B if A is at least as high on both axes and strictly higher on at least one. Five are non-dominated: V2-08, V2-17, V2-20, V2-29 and V2-38; only V2-38 also meets both base floors. Frontier membership is not approval, ranking, or evidence of feasibility.

The original workbook, its Pareto logic and fixed-action ranks are unchanged. The candidate CSV renames the original Pareto flag and adds two fields: the 2D frontier flag and its minimum annual base EBIT axis. Dashboard V14 retains its original data and logic; its presentation now clarifies the limited pilot and the thin VND 150m EBIT buffer in 2027.

### Model boundaries

This portfolio case uses normalized assumptions, not real company accounts, observed demand elasticity or a validated taxable-sales share. Product observations demonstrate threshold classification and do not determine sales weights. The annual models are independent and do not incorporate inter-year carryover, commercial rollout costs, competitor response or automatically induced substitution. The central pool saving is a hypothesis and must be verified net of incremental implementation costs. The current SKU lots, full standard, transaction-specific tax basis and independent legal/model review remain pending.

Statutory tax compliance is distinct from a pricing experiment. The illustration is not tax advice or an assertion of any named manufacturer’s financial exposure. Reformulation can be evaluated separately with verified demand, product classification, R&D/QA and cost data; it is not ranked in the 44-action grid.

Displays use rounded values for readability; decisions use the source's exact values. The included CSVs retain cached precision. Workbook V2 is unmodified; dashboard V14 data and logic are unchanged, with presentation-only wording updates. The candidate CSV renames the original Pareto flag and adds two Pareto-related fields, documented above. Commercial decision status remains HOLD. See [SHA256SUMS.txt](SHA256SUMS.txt) for file integrity. From the repository root, run `sha256sum -c SHA256SUMS.txt` to check unchanged files.

### Release naming and source lineage

The public filenames describe the deliverables rather than the internal development versions. The financial workbook is the frozen V2 model; the decision dashboard and staged stress results are V14. The report and presentation retain their original source labels for auditability:

| Source filename cited in the original documents | Public repository path |
|---|---|
| `FPA_Decision_Model_V2.xlsx` | [model/financial_model.xlsx](model/financial_model.xlsx) |
| `Source_Register.csv` | [data/source_register.csv](data/source_register.csv) |
| `Product_Tax_Register.csv` | [data/product_tax_register.csv](data/product_tax_register.csv) |

The public release uses a PDF-only management presentation; the editable PowerPoint is retained privately. Public filenames and navigation have been standardized. The source files, model formulas and numeric results are unchanged.

</details>
