# Evidence manifest (rolling snapshot, cutoff 2027-01-02T05:19:45Z)

Raw Cowrie logs are **retained on the sensor only** and are not published.
This manifest lets a reviewer re-derive `analysis/metrics.json`.

## Dataset

- Host path: `/home/jack/honeypot/var/log/cowrie/cowrie.json*` (129 files)
- Total lines: 6,137,738 (61 malformed)
- Cowrie: `3.0.13`
- Collector: Promtail `2.9.4` → Loki `2.9.4` (`job="cowrie"`), Grafana `10.2.3`

### Lines per file (valid JSON lines; sum equals total events)

| File | Lines |
|---|---|
| `cowrie.json` | 5,814 |
| `cowrie.json.2026-08-27` | 964 |
| `cowrie.json.2026-08-28` | 15,483 |
| `cowrie.json.2026-08-29` | 17,457 |
| `cowrie.json.2026-08-30` | 6,980 |
| `cowrie.json.2026-08-31` | 6,317 |
| `cowrie.json.2026-09-01` | 3,941 |
| `cowrie.json.2026-09-02` | 4,684 |
| `cowrie.json.2026-09-03` | 4,969 |
| `cowrie.json.2026-09-04` | 4,310 |
| `cowrie.json.2026-09-05` | 3,592 |
| `cowrie.json.2026-09-06` | 24,144 |
| `cowrie.json.2026-09-07` | 39,684 |
| `cowrie.json.2026-09-08` | 44,543 |
| `cowrie.json.2026-09-09` | 23,409 |
| `cowrie.json.2026-09-10` | 44,701 |
| `cowrie.json.2026-09-11` | 3,711 |
| `cowrie.json.2026-09-12` | 3,333 |
| `cowrie.json.2026-09-13` | 6,459 |
| `cowrie.json.2026-09-14` | 3,525 |
| `cowrie.json.2026-09-15` | 2,779 |
| `cowrie.json.2026-09-16` | 62,682 |
| `cowrie.json.2026-09-17` | 26,242 |
| `cowrie.json.2026-09-18` | 3,279 |
| `cowrie.json.2026-09-19` | 27,659 |
| `cowrie.json.2026-09-20` | 13,791 |
| `cowrie.json.2026-09-21` | 40,240 |
| `cowrie.json.2026-09-22` | 24,315 |
| `cowrie.json.2026-09-23` | 30,768 |
| `cowrie.json.2026-09-24` | 9,616 |
| `cowrie.json.2026-09-25` | 20,230 |
| `cowrie.json.2026-09-26` | 42,051 |
| `cowrie.json.2026-09-27` | 37,899 |
| `cowrie.json.2026-09-28` | 30,603 |
| `cowrie.json.2026-09-29` | 11,381 |
| `cowrie.json.2026-09-30` | 3,989 |
| `cowrie.json.2026-10-01` | 2,354 |
| `cowrie.json.2026-10-02` | 18,424 |
| `cowrie.json.2026-10-03` | 41,555 |
| `cowrie.json.2026-10-04` | 46,144 |
| `cowrie.json.2026-10-05` | 24,281 |
| `cowrie.json.2026-10-06` | 48,627 |
| `cowrie.json.2026-10-07` | 43,716 |
| `cowrie.json.2026-10-08` | 64,154 |
| `cowrie.json.2026-10-09` | 57,818 |
| `cowrie.json.2026-10-10` | 28,596 |
| `cowrie.json.2026-10-11` | 32,615 |
| `cowrie.json.2026-10-12` | 36,781 |
| `cowrie.json.2026-10-13` | 57,072 |
| `cowrie.json.2026-10-14` | 98,898 |
| `cowrie.json.2026-10-15` | 70,616 |
| `cowrie.json.2026-10-16` | 111,562 |
| `cowrie.json.2026-10-17` | 98,865 |
| `cowrie.json.2026-10-18` | 100,972 |
| `cowrie.json.2026-10-19` | 88,052 |
| `cowrie.json.2026-10-20` | 82,218 |
| `cowrie.json.2026-10-21` | 99,039 |
| `cowrie.json.2026-10-22` | 85,522 |
| `cowrie.json.2026-10-23` | 94,483 |
| `cowrie.json.2026-10-24` | 93,187 |
| `cowrie.json.2026-10-25` | 96,986 |
| `cowrie.json.2026-10-26` | 75,317 |
| `cowrie.json.2026-10-27` | 109,420 |
| `cowrie.json.2026-10-28` | 89,074 |
| `cowrie.json.2026-10-29` | 94,134 |
| `cowrie.json.2026-10-30` | 56,113 |
| `cowrie.json.2026-10-31` | 29,881 |
| `cowrie.json.2026-11-01` | 39,637 |
| `cowrie.json.2026-11-02` | 71,535 |
| `cowrie.json.2026-11-03` | 67,936 |
| `cowrie.json.2026-11-04` | 46,309 |
| `cowrie.json.2026-11-05` | 43,784 |
| `cowrie.json.2026-11-06` | 39,883 |
| `cowrie.json.2026-11-07` | 84,179 |
| `cowrie.json.2026-11-08` | 150,290 |
| `cowrie.json.2026-11-09` | 137,366 |
| `cowrie.json.2026-11-10` | 144,307 |
| `cowrie.json.2026-11-11` | 113,159 |
| `cowrie.json.2026-11-12` | 82,265 |
| `cowrie.json.2026-11-13` | 117,727 |
| `cowrie.json.2026-11-14` | 100,818 |
| `cowrie.json.2026-11-15` | 81,958 |
| `cowrie.json.2026-11-16` | 81,178 |
| `cowrie.json.2026-11-17` | 57,401 |
| `cowrie.json.2026-11-18` | 87,847 |
| `cowrie.json.2026-11-19` | 72,413 |
| `cowrie.json.2026-11-20` | 45,020 |
| `cowrie.json.2026-11-21` | 47,033 |
| `cowrie.json.2026-11-22` | 28,407 |
| `cowrie.json.2026-11-23` | 75,637 |
| `cowrie.json.2026-11-24` | 29,653 |
| `cowrie.json.2026-11-25` | 21,886 |
| `cowrie.json.2026-11-26` | 21,039 |
| `cowrie.json.2026-11-27` | 60,268 |
| `cowrie.json.2026-11-28` | 72,515 |
| `cowrie.json.2026-11-29` | 70,837 |
| `cowrie.json.2026-11-30` | 80,368 |
| `cowrie.json.2026-12-01` | 65,686 |
| `cowrie.json.2026-12-02` | 53,274 |
| `cowrie.json.2026-12-03` | 110,895 |
| `cowrie.json.2026-12-04` | 57,446 |
| `cowrie.json.2026-12-05` | 52,528 |
| `cowrie.json.2026-12-06` | 38,709 |
| `cowrie.json.2026-12-07` | 60,656 |
| `cowrie.json.2026-12-08` | 49,654 |
| `cowrie.json.2026-12-09` | 27,742 |
| `cowrie.json.2026-12-10` | 29,414 |
| `cowrie.json.2026-12-11` | 26,521 |
| `cowrie.json.2026-12-12` | 41,143 |
| `cowrie.json.2026-12-13` | 56,072 |
| `cowrie.json.2026-12-14` | 27,645 |
| `cowrie.json.2026-12-15` | 42,095 |
| `cowrie.json.2026-12-16` | 20,871 |
| `cowrie.json.2026-12-17` | 9,292 |
| `cowrie.json.2026-12-18` | 16,794 |
| `cowrie.json.2026-12-19` | 43,218 |
| `cowrie.json.2026-12-20` | 33,071 |
| `cowrie.json.2026-12-21` | 25,852 |
| `cowrie.json.2026-12-22` | 30,605 |
| `cowrie.json.2026-12-23` | 28,762 |
| `cowrie.json.2026-12-24` | 32,489 |
| `cowrie.json.2026-12-25` | 33,626 |
| `cowrie.json.2026-12-26` | 47,155 |
| `cowrie.json.2026-12-27` | 38,858 |
| `cowrie.json.2026-12-28` | 56,720 |
| `cowrie.json.2026-12-29` | 27,724 |
| `cowrie.json.2026-12-30` | 19,381 |
| `cowrie.json.2026-12-31` | 9,940 |
| `cowrie.json.2027-01-01` | 19,225 |

## What is / is not in this repo

- IN REPO: aggregates (`analysis/`), redacted hashes/destfile patterns,
  /16 volume buckets, top username/password/command strings (these are
  attacker guesses, not sensitive).
- NOT IN REPO: raw `cowrie.json*`, raw source IPs, payload contents,
  host keys, SSH private keys, OCI identifiers, sensor public IP.

## Re-derivation

Automated daily via `.github/workflows/daily-metrics.yml` (manual trigger:
Actions → daily-metrics → Run workflow). Manual equivalent is documented in
`docs/operations.md`.

## Health / continuity

- Per-day counts in `analysis/metrics.json`; any missing day is flagged by
  the renderer as a collection gap. Uptime percentage is not claimed.
