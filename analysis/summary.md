# Analysis summary (rolling snapshot, cutoff 2026-12-09T10:10:47Z)

Sensor is **still running**: this file regenerates every 24 hours.
Observation: `2026-08-27` → `ongoing`. Numbers below are a snapshot at
`2026-12-09T10:10:47Z` (5,398,465 events).

## Source

- Cowrie JSONL on sensor: `/home/jack/honeypot/var/log/cowrie/cowrie.json*`
  (105 files, 51 malformed lines): the same files Promtail ships to Loki
  (`job="cowrie"`).
- Parser: `scripts/parse_remote.py` (stdlib only, deployed fresh each run);
  renderer: `scripts/render.py`. Aggregates only. Raw logs stay on the
  sensor. No raw source IPs, payloads, or keys are published.

## Headline metrics

| Metric | Value |
|---|---|
| Total events | 5,398,465 |
| Unique source IPs | 12,522 |
| Sessions (`cowrie.session.connect`) | 665,203 |
| SSH events | 5,398,465 (100%) |
| Fake successful logins (`cowrie.login.success`) | 605,413 |
| Failed logins | 2,186 |
| Command-input events | 723,379 (+40,974 `command.failed`) |
| File-download events | 4,107 |
| File-upload events | 1,874 |
| Session duration median (n=664,941 matched close) | 2.2s; 607,605 < 10s; max ~18,022s |

## Events per UTC day

| Day (UTC) | Events |
|---|---|
| `2026-11-10` | 144,307 |
| `2026-11-11` | 113,159 |
| `2026-11-12` | 82,265 |
| `2026-11-13` | 117,727 |
| `2026-11-14` | 100,818 |
| `2026-11-15` | 81,958 |
| `2026-11-16` | 81,178 |
| `2026-11-17` | 57,401 |
| `2026-11-18` | 87,847 |
| `2026-11-19` | 72,413 |
| `2026-11-20` | 45,020 |
| `2026-11-21` | 47,033 |
| `2026-11-22` | 28,407 |
| `2026-11-23` | 75,637 |
| `2026-11-24` | 29,653 |
| `2026-11-25` | 21,886 |
| `2026-11-26` | 21,039 |
| `2026-11-27` | 60,268 |
| `2026-11-28` | 72,515 |
| `2026-11-29` | 70,837 |
| `2026-11-30` | 80,368 |
| `2026-12-01` | 65,686 |
| `2026-12-02` | 53,274 |
| `2026-12-03` | 110,895 |
| `2026-12-04` | 57,446 |
| `2026-12-05` | 52,528 |
| `2026-12-06` | 38,709 |
| `2026-12-07` | 60,656 |
| `2026-12-08` | 49,654 |
| `2026-12-09` | 10,756 |

<details>
<summary>Older days (75 days, click to expand)</summary>

| Day (UTC) | Events |
|---|---|
| `2026-08-27` | 964 |
| `2026-08-28` | 15,483 |
| `2026-08-29` | 17,457 |
| `2026-08-30` | 6,980 |
| `2026-08-31` | 6,317 |
| `2026-09-01` | 3,941 |
| `2026-09-02` | 4,684 |
| `2026-09-03` | 4,970 |
| `2026-09-04` | 4,309 |
| `2026-09-05` | 3,592 |
| `2026-09-06` | 24,144 |
| `2026-09-07` | 39,684 |
| `2026-09-08` | 44,543 |
| `2026-09-09` | 23,409 |
| `2026-09-10` | 44,701 |
| `2026-09-11` | 3,711 |
| `2026-09-12` | 3,333 |
| `2026-09-13` | 6,459 |
| `2026-09-14` | 3,525 |
| `2026-09-15` | 2,779 |
| `2026-09-16` | 62,682 |
| `2026-09-17` | 26,242 |
| `2026-09-18` | 3,279 |
| `2026-09-19` | 27,659 |
| `2026-09-20` | 13,791 |
| `2026-09-21` | 40,240 |
| `2026-09-22` | 24,315 |
| `2026-09-23` | 30,768 |
| `2026-09-24` | 9,616 |
| `2026-09-25` | 20,230 |
| `2026-09-26` | 42,051 |
| `2026-09-27` | 37,899 |
| `2026-09-28` | 30,603 |
| `2026-09-29` | 11,381 |
| `2026-09-30` | 3,990 |
| `2026-10-01` | 2,353 |
| `2026-10-02` | 18,424 |
| `2026-10-03` | 41,555 |
| `2026-10-04` | 46,144 |
| `2026-10-05` | 24,281 |
| `2026-10-06` | 48,627 |
| `2026-10-07` | 43,716 |
| `2026-10-08` | 64,154 |
| `2026-10-09` | 57,818 |
| `2026-10-10` | 28,596 |
| `2026-10-11` | 32,615 |
| `2026-10-12` | 36,781 |
| `2026-10-13` | 57,072 |
| `2026-10-14` | 98,898 |
| `2026-10-15` | 70,616 |
| `2026-10-16` | 111,562 |
| `2026-10-17` | 98,865 |
| `2026-10-18` | 100,972 |
| `2026-10-19` | 88,052 |
| `2026-10-20` | 82,218 |
| `2026-10-21` | 99,039 |
| `2026-10-22` | 85,522 |
| `2026-10-23` | 94,483 |
| `2026-10-24` | 93,187 |
| `2026-10-25` | 96,986 |
| `2026-10-26` | 75,317 |
| `2026-10-27` | 109,420 |
| `2026-10-28` | 89,074 |
| `2026-10-29` | 94,134 |
| `2026-10-30` | 56,113 |
| `2026-10-31` | 29,881 |
| `2026-11-01` | 39,637 |
| `2026-11-02` | 71,535 |
| `2026-11-03` | 67,936 |
| `2026-11-04` | 46,309 |
| `2026-11-05` | 43,784 |
| `2026-11-06` | 39,883 |
| `2026-11-07` | 84,179 |
| `2026-11-08` | 150,290 |
| `2026-11-09` | 137,366 |

</details>

`2026-12-09` is partial at cutoff: do not annualize.

### Top usernames

| # | Value | Tries |
|---|---|---|
| 1 | `root` | 231,782 |
| 2 | `ubuntu` | 64,745 |
| 3 | `admin` | 46,385 |
| 4 | `user` | 20,458 |
| 5 | `y2unix` | 18,860 |
| 6 | `0` | 6,507 |
| 7 | `deploy` | 4,650 |
| 8 | `test` | 3,648 |
| 9 | `user1` | 2,494 |
| 10 | `345gs5662d34` | 2,192 |

### Top passwords

| # | Value | Tries |
|---|---|---|
| 1 | `123456` | 16,385 |
| 2 | `123` | 8,526 |
| 3 | `1234` | 7,757 |
| 4 | `0` | 7,017 |
| 5 | `12345678` | 4,742 |
| 6 | `1` | 3,844 |
| 7 | `password` | 3,626 |
| 8 | `root` | 3,595 |
| 9 | `12345` | 3,526 |
| 10 | `admin` | 3,303 |

### Top commands

| # | Value | Tries |
|---|---|---|
| 1 | `uname -s -v -n -r -m` | 289,932 |
| 2 | `echo -e "\x6F\x6B"` | 11,273 |
| 3 | `hostname` | 7,412 |
| 4 | `/bin/./uname -s -v -n -r -m` | 5,874 |
| 5 | `uname -a` | 5,571 |
| 6 | `echo xsec` | 4,818 |
| 7 | `whoami` | 4,306 |
| 8 | `cd ~; chattr -ia .ssh; lockr -ia .ssh` | 4,042 |
| 9 | `cd ~ && rm -rf .ssh && mkdir .ssh && echo "ssh-rsa AAAAB3Nza…` | 3,897 |
| 10 | `export PATH=/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bi…` | 3,672 |

### Command categories

| Category | Events |
|---|---|
| `destructive` | 8,461 |
| `discovery` | 335,756 |
| `downloader` | 96 |
| `empty` | 9 |
| `other` | 118,095 |
| `persistence-privilege` | 3,358 |
| `shell-exec` | 257,604 |

## Limitations that shape these numbers

- One SSH-only sensor, one region.
- Cowrie emulation + Free Tier resource limits bias what is recorded.
- Geo/attribution claims are out of scope (see `docs/limitations.md`).

Full tables: `metrics.json`. Loki equivalents in `dashboard/README.md`.
