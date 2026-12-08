Base: princeton-vl/DPVO @ 0ac95b656d1fda91c271d2a106460d19ad966fc7 (main, 2026-11-19)

| Commit | Source | Type | Why |
|---|---|---|---|
| _hash_1_ | ours | instrumentation | `DPVO`: `vamr_log` attribute (default `None`: nothing recorded). When a runner sets it to a list, `__call__` records the `motion_probe()` value of each frame before initialisation; the value is computed once and compared to 2.0 as before |
| _hash_2_ | ours | instrumentation | `DPVO.keyframe`: with `vamr_log` set, records the motion value `m / 2` of the candidate frame (`n - KEYFRAME_INDEX`) and, when it is removed, its frame counter and the frame its pose becomes relative to. Threshold and removal unchanged |
| _hash_3_ | ours | instrumentation | `DPVO`: with `vamr_log` set, records the proximity loop-closure edges added in `__call__` and `terminate` (unique frame-counter pairs, helper `_vamr_loop_pairs`) and each global bundle adjustment (frame counter, number of edges). `terminate` holds `edges_loop()` in a variable before `append_factors`; same call, same edges |
