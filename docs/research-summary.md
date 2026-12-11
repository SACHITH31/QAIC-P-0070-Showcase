# AI research | Evidence and interpretation

All figures are aggregate, previously reported research results. No dataset records, trained artifacts, individual predictions, actual decision cutoffs or software implementation are distributed.

## 1. Dataset evidence

| Dataset | Role | Published license |
|---|---|---|
| [ModSec-WP v2](https://zenodo.org/records/21872151) | Primary labelled HTTP dataset | CC BY 4.0 |
| [Thirty-Day HTTP v1](https://zenodo.org/records/17178461) | External WAF-selected diagnostic | CC BY 4.0 |

| Primary dataset | Count |
|---|---:|
| Original records | 108,883 |
| Prepared training rows | 17,762 |
| Training request templates | 391 |
| Historical development validation rows | 207 |

The original final test remains locked. Acquired archives were verified against publisher checksums. A privacy-reviewed independent legitimate-traffic cohort is still unavailable.

## 2. Classical model findings

The current local demo uses an existing verified histogram gradient boosting candidate. Multiple classical models were trained and compared.

![Phase 03B historical development metrics and Phase 03D external coverage, separate panels](../assets/visuals/research-evidence.svg)

### Historical Phase 03B development validation

| Metric | Value | Meaning |
|---|---:|---|
| Precision | 96.55% | Share of flagged rows that were labelled attacks |
| Recall | 39.44% | Share of labelled attack rows flagged |
| F1 | 56.00% | Harmonic mean of precision and recall |
| Average precision | 89.81% | Summary of precision–recall ranking |
| Observed FPR | 0.74% | Share of labelled normal rows incorrectly flagged |

These are historical development measurements on a small cohort. High precision does not mean high recall or deployment accuracy. Low recall and unstable threshold transfer are important limitations. Phase 03C internal grouped assessment found that repeated templates could make request-level metrics appear stronger than template-level results.

## 3. Independent diagnostic (Phase 03D)

Six frozen classical models were assessed on **130,298 WAF-selected requests across 14,962 observed external templates**.

| Research reference | Request coverage |
|---|---:|
| Full linear | 84.58% |
| Four-component linear | 85.65% |

Both figures use the original 5% calibration target, not a measured external FPR. They measure how often models flagged the WAF-selected cohort. WAF means web application firewall. A WAF selection is not independently confirmed malicious ground truth.

The external cohort lacks independently verified normal traffic, so external FPR, verified malicious recall, precision, F1 and deployment effectiveness remain unavailable. Similar coverage alone does not establish the adequacy of four-dimensional features.

## 4. Simulator pilot (Phase 04A–04E)

![Matched quantum pilot results and repeated-workload optimization](../assets/visuals/simulator-results.svg)

A four-qubit CPU simulator classifier was trained and compared with matched linear and RBF controls in one real rotation. The disjoint fit, calibration and assessment groups contained 64, 32 and 32 templates respectively. Assessment had 16 normal and 16 attack-labelled templates. The quantum and RBF classifiers matched at 98.10% AP, but both had 0% attack recall at the frozen cutoffs. Linear recall was 31.25%. Zero observed false positives out of 16 normal templates does not establish a reliable low population FPR.

The state-reuse benchmark improved median repeated two-row inference from 35.302 ms to 0.193 ms against a reference recomputing both states for every pair. This is CPU caching performance on a small repeated workload, not quantum advantage or physical hardware latency.

[Full public simulator pilot summary](simulator-pilot.md).

## 5. Engineering verification

Phase 03D reported 49 passing Python tests, dependency checks, TypeScript and all three frontend builds. UI-01B reviewed 64 page/viewport combinations. This showcase update did not execute new training or application tests.

## 6. Scientific takeaway

Classical AI and an offline quantum simulator pilot are implemented; research effectiveness remains limited. Expanded grouped evaluation, calibration reliability and independent evidence are the next objectives. The demo remains monitor-only.

**Dataset attribution:** Eko Sakti Pramukantoro, *WordPress Web Attack Audit Log Dataset (ModSec-WP)* v2, linked Zenodo deposit; Geza Lucz, Thirty-Day HTTP v1, linked Zenodo deposit. See the [collection and anonymization paper](https://www.mdpi.com/2306-5729/10/11/186). Publisher terms apply.

[Current status](project-status.md) · [FAQ](faq.md) · [Home](../README.md)
