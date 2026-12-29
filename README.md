# Machine learning layer for Al Akhawayn University's SIEM

An unsupervised anomaly detection layer built for Al Akhawayn University's Elastic Stack SIEM, running live on an IT Services (ITS) Linux server since December 1, 2026. Every 30 minutes it aggregates firewall logs inside Elasticsearch, compares each source address against similar peers, and writes a short ranked list of explained alerts to Kibana.

This was my final-year B.S. Computer Science (Big Data Analytics) capstone, supervised by Pr. Driss Kettani in collaboration with AUI IT Services. Because the production code and logs are confidential, this repository documents the system and its evaluation.

**Live demo:** [Try the interactive browser simulator](https://monumental-sprite-07ca71.netlify.app). It runs the exact scoring logic ported to JavaScript on synthetic traffic, letting you inject a port scan, network sweep, connection flood, or large upload and watch alerts fire.

## Why build this

Rule-based SIEM detection only catches patterns written in advance, creates alert fatigue when busy machines cross fixed thresholds, and does not rank alerts by severity. Elastic offers commercial anomaly detection, so ITS wanted a lightweight, CPU-only alternative built with free tools that stays entirely on their servers and explains every alert directly to analysts.

## Architecture

```mermaid
flowchart LR
    FW["Campus Firewall"] -->|traffic logs| ES_LOGS["Elasticsearch\nFirewall Logs (read-only)"]
    ES_LOGS -->|30-min aggregations| JOB["ML Job (Python + cron)\nCount -> Score -> Select -> Explain"]
    MODEL["Local Files\n30-day counts + JSON model\nweekly retrain + daily view"] <--> JOB
    JOB -->|alerts & health| ES_OUT["Elasticsearch\nAlert & Health Indices"]
    ES_OUT --> KIB["Kibana Dashboard\nSecurity Analysts"]
```

- **Read-only on logs:** Raw firewall logs are never modified or downloaded; Elasticsearch computes per-address counts directly.
- **Fail-safe scheduling:** Runs via cron every 30 minutes (~10 seconds per run), uses a lock file to prevent overlaps, catches up missed windows in order, and deduplicates alerts with fixed IDs.
- **No auto-blocking:** The layer only surfaces ranked cases; security analysts always make the final call.

## How scoring works

1. **Aggregate.** Every 30 minutes, Elasticsearch counts six features per source address: connections, distinct destinations, distinct ports, bytes sent, blocked connections, and share of blocked connections.
2. **Group peers.** Addresses are split into three groups (outside addresses, ordinary campus machines, and busy campus servers) so a laptop is not judged against a core server. Outside addresses are scored only on allowed traffic (4 features) because blocked internet scans are constant background noise; campus machines keep all 6.
3. **Score rarity.** The first design used a modified z-score, which failed on real logs because most hosts have zero spread on sparse features. I replaced it with an empirical upper-tail rarity table per group and feature (related to ECOD), mapped onto a z-score scale (for example, 3.72 means 1 in 10,000 training rows). A host's score is its highest rarity so every alert has one clear main cause.
4. **Select cases.** Alert thresholds are set on training traffic and checked on held-out traffic (1 in 10,000 rows, or 1 in 2,000 for the smaller busy group). Alerts merge into one case per address per day, capped at 10 new cases per day released across the day. An urgent line (1 in 100,000) bypasses the cap.
5. **Explain.** Each alert carries a severity level and up to three plain reasons comparing actual values against typical peers (for example: `480 ports (usual 3)`).

Every Sunday, a retraining job builds a new model from the last week of saved counts and swaps it in only if it passes a validation check on a held-out day. A daily view also aggregates each host across 24 hours to catch slow scans that stay small in any single 30-minute window.

## Evaluation on real traffic

The codebase has more than 1,000 automated pytest tests on synthetic traffic, plus four evaluations on roughly one week of real AUI firewall traffic (all figures rounded for confidentiality):

- **Aggregation accuracy and speed:** Counts matched raw records exactly across 50 sampled real addresses. Each 30-minute run finishes in about 10 seconds on CPU.
- **Held-out stability:** Trained on earlier hours and tested on 8 unseen hours with no injected attacks, outside addresses averaged about 0.6 alerts per half hour vs. 0.9 on training hours.
- **Synthetic attack injection:** Planted attacks of increasing size into real 30-minute windows to find the smallest size caught:

| Injected attack | Outside (allowed traffic) | Ordinary campus machine |
|---|---|---|
| Port scan | ~500 ports | ~5,000 ports |
| Network sweep | ~150 machines | ~2,000 machines |
| Connection flood | ~10,000 connections | ~10,000 (when blocked) |
| Large upload | ~500 MB | Not caught at tested sizes |

- **Slow scans:** The daily view caught slow external scans down to about 15 new ports per half hour in initial two-day tests.
- **Comparison against Isolation Forest:** Across 30 injected attacks at the same alert rate, the rarity score beat Isolation Forest on 11, lost on 3, tied on 5, and both missed 11 (mostly slow scans and campus floods/uploads). Scoring outside addresses on allowed traffic also cut external false alerts by roughly half compared to the initial design.

## Limitations

- Rare does not always mean malicious; analyst review is always required.
- Sees connection counts and metadata only, not packet payloads or inter-arrival timing (so low-volume beaconing is missed).
- Each source address is scored individually, so distributed attacks spread across many hosts stay small per host.
- Large transfers and slow scans from campus hosts are harder to flag because busy campus servers set a high baseline.

## Status

Live on an ITS Linux server since December 1, 2026: runs every 30 minutes, writes alerts for outside addresses (campus machines are counted and scored with alerts staged next), and retrains weekly.

## Stack

Python, pandas, NumPy, Elasticsearch, Kibana, cron, pytest. scikit-learn was used for the Isolation Forest benchmark.

## Author

Mohamed Riad Lahrichi
