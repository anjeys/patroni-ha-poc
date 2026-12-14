# Evidence of CI run 49375766459

| Drill | When (UTC) | Numbers | Verdict |
|---|---|---|---|
| access | 2026-12-14T19:47:40+00:00 | VIP moved 5 s, first write 5 s | pass |
| failover | 2026-12-14T19:48:22+00:00 | new leader 22 s, first write 37 s, fence 17 s | pass |
| pitr | 2026-12-14T19:49:10+00:00 | restored to 2026-12-14 19:48:33 | pass |
| versions | 2026-12-14T19:47:34+00:00 | 11 packages and binaries resolved | pass |

4 evidence files, 0 not a pass
