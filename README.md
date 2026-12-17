# experiment-flask

Python/Flask fault-injection target for my bachelor's thesis **"Evaluation of Self-Healing Mechanisms in CI/CD Pipelines"** (Riga Technical University, 2026). It repeats part of the Spring Boot experiments on a second technology stack, to check whether the self-healing results depend on the application or on the CI pipeline.

Companion repos:
- [`experiment-java`](https://github.com/k6gnn/experiment-java): the main Spring Boot target and the full set of experiments
- [`New-Experiment-Stack`](https://github.com/k6gnn/New-Experiment-Stack): data collection, log labeling, and training scripts for the two ML components (M13, M14)

## Structure

- `app/`: Flask application (models, repository, services, routes)
- `tests/`: pytest test suite, also the target of the flaky-test injection
- `scripts/`: fault injection (`inject_failure.py`), the experiment runner (`run_experiment.ps1`), result collection for each CI system, and the M13/M14 prediction scripts
- `models/`: trained M13 failure classifier and M14 proactive predictor (same models as in `experiment-java`)
- `experiment_results/`: results of experiment E8 (`results.csv`) and the collected run data
- `.github/workflows/`, `.gitlab-ci.yml`, `Jenkinsfile`: CI pipelines equivalent to the Java ones
- `requirements.txt`, `pyproject.toml`, `pytest.ini`: Python project configuration

## What this demonstrates

- The same self-healing pipeline design applied to a Python service, not only to Java
- Fault injection of flaky-test, configuration, and infrastructure failures on GitHub Actions
- A tested, CI-integrated Flask service with its own pytest suite

## Results (experiment E8, GitHub Actions)

| Injected failure | Runs | Outcome | Recorded duration |
|---|---|---|---|
| Flaky test | 3 | Recovered by retry in all 3 runs | 157 to 170 s |
| Configuration | 3 | Not recovered (pipeline stopped early) | 84 to 89 s |
| Infrastructure | 3 | Not recovered | 101 to 115 s |

This matches the Java results: on GitHub Actions, retries recover flaky tests, while deterministic failures need a human fix. The configuration validation gate's value is that it stops a broken pipeline early instead of letting it run all stages. Durations are the `mttr_seconds` values in `experiment_results/results.csv`, which also links each GitHub Actions run.

## Thesis

"Evaluation of Self-Healing Mechanisms in CI/CD Pipelines", bachelor's thesis, Computer Systems, Riga Technical University, 2026. The full text is available on request.
