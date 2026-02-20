# Performance Baseline (freeze)

Date: 2026-02-20

This file captures a performance baseline snapshot for the repository. This is a "performance freeze" commit — it does not change runtime logic and serves only to record the observed metrics so future PRs can be compared against this baseline.

Summary (60s profiling run, attach collection):

- CPU stability: no dominant managed hotspots observed; majority of samples resolved to generic thread/OS frames.
- Allocation rate: ~0.072 MB/sec (≈75,754 B/s averaged over 60s).
- GC summary (summed/per-second samples): Gen0 = 3, Gen1 = 1, Gen2 = 0. Total GC pause time ≈ 11.6 ms over the 60s capture.
- ThreadPool: stable between 5–6 worker threads during capture.

Notes & policy:

- This commit is intentionally non-functional: no refactors, no optimizations, and no runtime logic changes.
- Tag: `perf-baseline-stable` points to the commit that introduced this baseline file and enforcement check.

Developer guidance for future PRs:

- If your change touches suspected hot paths (application code in `v2rayN/`, `v2rayN.Desktop/`, `ServiceLib/`, `GlobalHotKeys/`, `AmazTool/`, or other core runtime code), include a profiling comparison in the PR description. A profiling comparison should include: the trace/counters used, a short summary of any CPU or allocation deltas, and the command or script to reproduce the profiling run.
- Small cosmetic or documentation-only changes do not require profiling. Code changes that affect runtime behavior must follow the above requirement.

See also: `.github/PULL_REQUEST_TEMPLATE.md` and `.github/workflows/perf-check.yml` for automated PR guidance and CI checks.

Maintainers may update the baseline file only by creating a new performance-baseline commit and tagging it explicitly (do not modify this file silently).

---
Checksum-note: This file records measured values from a single 60s profiling run and should be treated as a baseline snapshot, not a guaranteed SLA.
