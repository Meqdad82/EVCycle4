# Source provenance

The R2 manuscript cited an earlier public repository snapshot at commit `a8975bb1166eb441bb1679618f20a160e583a8b0`. The source records state that this snapshot exposed documentation and a binary archive, but not an unpacked package that could be compared file by file.

The package in this directory was reconstructed from the documented project interface, manuscript descriptions, and available workflow specifications. The author confirmed on 2026-11-26 that this is the intended source snapshot for publication. It is not represented as a recovered copy of the earlier binary, as a byte-for-byte continuation of that implementation, or as an implementation of the previously cited but unverified navigation-method paper.

The included reference results are synthetic `MockRouter` outputs. `MockRouter` uses hard-coded route-average speed and speed-cap presets for selected road-class, time, and weekday buckets; these are illustrative fixtures, not empirical traffic estimates. The three additional comparison signals use internal calibration targets; they are regression fixtures, not independent method baselines. No measured GPS or telematics observations are included.

Repository: <https://github.com/Meqdad82/EVCycle2>

Before release, upload this exact source, run the documented tests and offline validation on a clean checkout, inspect the resulting files, and record the full commit hash or immutable tag URL. Do not claim an external release until those steps are complete.