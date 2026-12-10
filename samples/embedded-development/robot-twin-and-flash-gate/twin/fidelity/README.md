# The twin's error on the recorded pushes

`fidelity.py` measures the twin's error against the frozen recorded pushes as the verification plan defines it
([`../verification-plan.md`](../verification-plan.md) §3 to §5). `checks/fidelity.sh` calls `measure()`; the `twin`
server (build plan item 6) is to call the same, and it reads the dataset in `../data/recorded-pushes/`, never the
generator in `rehearsal/reference-model/`.

| Step | Function | From |
| --- | --- | --- |
| The frozen dataset: every file's SHA-256 against `manifest.json`, the manifest's against `checks/limits.json` | `read_dataset` | [VP §6, §7] |
| The push from the start of each trace, from the fact entries and the trace only, never the twin | `estimate_push` | [VP §4] `push-from-trace v1` |
| Peak tilt and time to recover from the trace | `recorded_metrics` | [VP §3] |
| The twin's push test with the estimated push, the recording's initial tilt and battery voltage, seeds 1 to 5 | `replay` | [VP §4] |
| T1 to T3, the guard band, J_err | `compare`, `measure` | [VP §5] |

The replay runs `twin/harness/push.py` unchanged: `recording_conditions` puts the recording's initial tilt and battery
voltage in place of the ones a seed draws, and leaves the seed's IMU bias and noise (and `push.draw`, after the replay).
The firmware is the one the robot ran (`rb1-recording.json` names its source commit and controller image); the twin
refuses its host library unless it is the build its `candidate.json` records.

## Run

From `samples/embedded-development/robot-twin-and-flash-gate`, in the image of this folder's `Dockerfile` (the twin's
image with PyArrow), with the candidates built as in `rehearsal/seed-checks/README.md` into `$RUN/candidates`:

```bash
docker build -t rb1-twin twin/tools/
docker build -t rb1-twin-fidelity twin/fidelity/
docker run --rm -u "$(id -u):$(id -g)" -v "$PWD":/sample:ro -v "$RUN":/run-out -w /sample rb1-twin-fidelity \
  checks/fidelity.sh --run /run-out/candidates/baseline --results /run-out/results
docker run --rm -u "$(id -u):$(id -g)" -e RB1_CANDIDATES=/run-out/candidates -v "$PWD":/sample:ro \
  -v "$RUN":/run-out -w /sample/twin/fidelity/tests rb1-twin-fidelity python -m unittest -v test_fidelity
```

`results/fidelity.json` holds, under `details`, the twin version, every push's estimate, its recorded and replayed
peak tilt and time to recover, their errors, both verdicts, the guard band and J_err, and the largest of each.
A PyPI mirror can be given to the image build with `--build-arg PIP_INDEX_URL=<mirror>/simple`; `requirements.txt` pins
PyPI's SHA-256 of each wheel.

## Third-party components

On top of the twin's (`../README.md`), fetched at build time and not included in the repository:
[PyArrow](https://arrow.apache.org/docs/python/) 26.0.1, Apache-2.0.
