# Evidence of CI run 46434191257

| Drill | When (UTC) | Numbers | Verdict |
|---|---|---|---|
| access | 2026-11-30T14:05:45+00:00 | VIP moved 3 s, first write 3 s | pass |
| failover | 2026-11-30T14:06:27+00:00 | new leader 22 s, first write 37 s, fence 17 s | pass |
| pitr | 2026-11-30T14:07:22+00:00 | restored to 2026-11-30 14:06:38 | pass |
| versions | 2026-11-30T14:05:41+00:00 | 11 packages and binaries resolved | pass |

4 evidence files, 0 not a pass
