# EVCycle

EVCycle is a Python package for generating one-second electric-vehicle speed, elevation, grade, and distance records from a trip request and routing-provider metadata. Its contribution is a transparent route-to-cycle workflow with an offline router, provider adapters, CSV output, descriptive metrics, and callable uncertainty utilities.

The source snapshot is version 1.0.0 in `pyproject.toml`. It is an author-approved reconstruction of the documented interface and workflow. The earlier binary distribution was unavailable for source-level comparison, so this release does not claim byte-for-byte continuity with that binary or implementation of an unverified published algorithm. See `SOURCE_PROVENANCE.md`.

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.24555616.svg)](https://doi.org/10.5281/zenodo.24555616)

## Installation and offline example

Requirements are Python 3.10 or later and the dependencies in `pyproject.toml`.

~~~bash
python -m pip install -e ".[dev]"
pytest -q
python run_validation.py
~~~

The `mock` router is deterministic and does not need network access or credentials. For example:

~~~python
from evcycle import generate_cycle
from evcycle.export import export_csv

cycle = generate_cycle(
    lat_start=39.9042,
    lon_start=116.4074,
    lat_end=39.9592,
    lon_end=116.4584,
    departure_time="08:00",
    day_of_week="monday",
    month=1,
    router="mock",
    seed=42,
)
export_csv(cycle, "cycle.csv")
~~~

Output columns are `time_s`, `speed_ms`, `speed_kmh`, `elevation_m`, `acceleration_ms2`, `road_grade_pct`, and `distance_m`.

## Router behavior and limits

- `MockRouter` estimates distance from great-circle distance, assigns a broad road class, and creates deterministic synthetic elevation. It does not query maps or represent observed traffic.
- `OSRMRouter` uses provider route distance and duration and supplies flat elevation.
- `OpenRouteServiceRouter` uses route distance and duration and interpolates returned elevation when available. It requires `ORS_API_KEY`.
- Online adapters estimate a speed cap from average route speed; neither adapter supplies measured vehicle speed traces or segment-specific speed caps.
- Time-of-day and weekday adjustments are generic software heuristics. The month input is accepted but does not currently affect the mock traffic rule.
- Stops, transitions, grade response, and speed variation are configured synthesis assumptions, not a calibrated driver model.
- `CycleMetrics` includes a simplified tractive-energy proxy. It is not a battery or validated consumption model.
- Monte Carlo and Sobol--Jansen routines accept user-supplied models. Their default distributions are examples, not population estimates.

The five scenarios in `reference_results/` use `MockRouter`; no measured GPS or telematics dataset is included. `MockRouter` uses hard-coded synthetic route-average speed and speed-cap presets for selected road-class, time, and weekday buckets. These are illustrative fixtures, not empirical traffic estimates. The three additional signals in the comparison files are internal regression fixtures with fixed summary-target calibration; they must not be presented as literature baselines or independent evidence of method quality. The stored outputs document software behavior only.

## Citation and license

See `CITATION.cff` for the recommended citation and `LICENSE` for the MIT license text. Before journal submission, create an immutable release and use its exact tag or commit link in the manuscript.
