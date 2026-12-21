# Evidence of CI run 50784871379

| Drill | When (UTC) | Numbers | Verdict |
|---|---|---|---|
| access | 2026-12-21T11:01:37+00:00 | VIP moved 5 s, first write 5 s | pass |
| failover | 2026-12-21T11:02:21+00:00 | new leader 22 s, first write 38 s, fence 17 s | pass |
| pitr | 2026-12-21T11:03:14+00:00 | restored to 2026-12-21 11:02:34 | pass |
| versions | 2026-12-21T11:01:30+00:00 | 11 packages and binaries resolved | pass |

4 evidence files, 0 not a pass
