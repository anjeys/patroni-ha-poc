# Evidence of CI run 52289733939

| Drill | When (UTC) | Numbers | Verdict |
|---|---|---|---|
| access | 2026-12-28T12:02:27+00:00 | VIP moved 3 s, first write 4 s | pass |
| failover | 2026-12-28T12:03:05+00:00 | new leader 32 s, first write 32 s, fence 17 s | pass |
| pitr | 2026-12-28T12:03:52+00:00 | restored to 2026-12-28 12:03:18 | pass |
| versions | 2026-12-28T12:02:22+00:00 | 11 packages and binaries resolved | pass |

4 evidence files, 0 not a pass
