Base: princeton-vl/DPVO @ 0ac95b656d1fda91c271d2a106460d19ad966fc7 (main, 2026-11-19)

| Commit | Source | Type | Why |
|---|---|---|---|
| _hash_1_ | ours | instrumentation | `DPVO`: `vamr_log` attribute (default `None`: nothing recorded). When a runner sets it to a list, `__call__` records the `motion_probe()` value of each frame before initialisation; the value is computed once and compared to 2.0 as before |
