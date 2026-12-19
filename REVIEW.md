<!-- openrabbit:review-template v1 -->
# Review rules for RESMP-DEV/phonon-research

## What matters

- Model weights, training data, adapters, audio, and run outputs stay outside the repository, per README's data boundary.
- A change touching `tools/profile-miner/run.sh` keeps its documented app-binary expectation that `target/release/phonon-mine` is reachable at the repository root.
- A change touching `scripts/eval_profile_prefix.py` preserves its app-checkout execution model and the `--fixtures` argument for this repository's fixtures.

## Blocking

- A change that adds or moves the documented app binary locations without the README co-change blocks merge because the miner falls back to the slower Python extractor and the evaluator cannot find the app.

## Accepted

- The slower Python code extractor fallback for `run.sh` is accepted behavior documented in README.

## Severity calibration

- **critical:** A change leaks private model weights, training data, audio, or run outputs into the repository.
- **high:** A documented app-checkout integration contract is broken.
- **medium:** A path, fixture, or fallback behavior changes without a corresponding README update.
- **low:** Research-tool clarity with no behavioral defect.

## Verification

- The touched script is run with the command its README names for it, with the exit code in the PR body.
- README cross-references updated when documented paths or workflow assumptions change.
