# Release checklist

- [ ] Confirm that the public repository contains this exact author-approved source snapshot.
- [ ] Confirm the `LICENSE` and `CITATION.cff` files are included.
- [ ] Install the package from a clean Python 3.10+ environment.
- [ ] Run `pytest -q` and record the result.
- [ ] Run `python run_validation.py` and inspect all generated CSV and figure files.
- [ ] Check that the README and manuscript describe the outputs as synthetic MockRouter scenarios.
- [ ] Ensure the hard-coded MockRouter speed and speed-cap presets are described as synthetic fixtures, not empirical traffic estimates.
- [ ] Do not present calibrated internal controls as literature baselines.
- [ ] Create an immutable release tag only after the preceding checks pass.
- [ ] Record the full release commit hash and replace the mutable repository URL in the manuscript metadata table.
- [ ] Confirm the version, source link, and archived results agree before journal submission.