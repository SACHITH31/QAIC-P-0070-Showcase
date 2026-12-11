# Research summary

This page publishes aggregate evidence only. It does not distribute dataset records, fitted model artifacts, thresholds, predictions, source code or unpublished implementation details.

## Datasets

| Dataset | Purpose | Published license |
|---|---|---|
| [ModSec-WP v2](https://zenodo.org/records/21872151) | Primary labelled HTTP research dataset | CC BY 4.0 |
| [Thirty-Day HTTP v1](https://zenodo.org/records/17178461) | External WAF-selected diagnostic | CC BY 4.0 |

The primary workbook contained 108,883 records before preparation. The grouped training partition contained 17,762 rows across 391 observed request templates. Historical development validation contained 207 rows. The original final test partition remains locked.

The external diagnostic evaluated 130,298 WAF-selected requests across 14,962 observed external templates after exclusions. Publisher checksums were verified for the acquired archives. The project has not yet established an approved independent legitimate-traffic cohort.

Dataset attribution: Eko Sakti Pramukantoro, *WordPress Web Attack Audit Log Dataset (ModSec-WP)* v2, linked Zenodo deposit; Geza Lucz, Thirty-Day HTTP v1, linked Zenodo deposit. See also the [collection and anonymization paper](https://www.mdpi.com/2306-5729/10/11/186). The original publishers retain their dataset terms.

## Classical AI findings

Multiple classical models have been trained and compared. The existing local demonstration uses a verified histogram gradient boosting research candidate.

| Historical Phase 03B development metric | Result |
|---|---:|
| Precision | 96.55% |
| Recall | 39.44% |
| F1 | 56.00% |
| Average precision | 89.81% |
| Observed false-positive rate | 0.74% |

These measurements concern a small historical development partition, not independent deployment performance. The low recall and unstable threshold transfer are important limitations.

The later internal grouped assessment compared additional representations and models. Some request-level metrics were high, but repeated templates made those results insufficient to establish broad detection capability.

## External diagnostic

Six frozen classical models were assessed against the external WAF-selected cohort. The full and four-component linear research references had 84.58% and 85.65% request coverage respectively at the original 5% calibration target. These figures describe agreement with WAF-selected traffic, not confirmed malicious recall, accuracy or realized external FPR. The cohort lacks independently verified normal traffic and confirmed malicious ground truth.

The study therefore establishes limited external diagnostic evidence, not production effectiveness. The system remains monitor-only.

## Engineering verification

Phase 03D reported 49 passing Python tests, passing dependency checks, TypeScript and three frontend builds. The previous UI review covered 64 page/viewport combinations. No new model training or tests were executed to create this public showcase.

[Current status](project-status.md) · [Roadmap](roadmap.md) · [Home](../README.md)
