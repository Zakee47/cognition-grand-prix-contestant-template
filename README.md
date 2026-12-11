<h1 align="center">Cognition Grand Prix · Contestant Starter</h1>

<p align="center">
  <b>Train a driver. Run a local lap. Submit your policy.</b><br/>
  <sub>A Python starter kit for developing and validating a Cognition Grand Prix entry.</sub>
</p>

<p align="center">
  <img alt="Local runtime: Python 3.10+" src="https://img.shields.io/badge/local-Python%203.10%2B-376d9c?style=flat-square&amp;logo=python&amp;logoColor=white"/>
  <img alt="Baseline: NumPy" src="https://img.shields.io/badge/baseline-NumPy-167875?style=flat-square&amp;logo=numpy&amp;logoColor=white"/>
  <img alt="Official runtime: PyTorch 2.6.0" src="https://img.shields.io/badge/official-PyTorch%202.6.0-c34126?style=flat-square&amp;logo=pytorch&amp;logoColor=white"/>
  <img alt="Official runtime: CUDA 12.4" src="https://img.shields.io/badge/official-CUDA%2012.4-42782a?style=flat-square&amp;logo=nvidia&amp;logoColor=white"/>
</p>

<p align="center">
  <img src="docs/assets/toy-lap.gif" alt="The local toy driver completes a lap, with its RGB camera view next to an overhead position marker and lap progress" width="816"/><br/>
  <sub>Sped-up recording of a local toy lap with a telemetry overlay. Not footage from an official circuit.</sub>
</p>

<p align="center">
  <a href="#the-pipeline-at-a-glance">Pipeline</a> ·
  <a href="#demo">Demo</a> ·
  <a href="#quick-start">Quick start</a> ·
  <a href="#what-to-submit">Submission</a> ·
  <a href="#find-the-right-guide">Guides</a>
</p>

---

## The problem

A Cognition Grand Prix driver has to turn camera frames, speed, and race observations into steering and target speed within the worker's action deadline. This starter provides example drivers, training code, a toy simulator for checking that weights load and a policy can finish a lap, and the entry point the official worker imports. A completed toy lap checks the local workflow, not whether a policy is ready to race.

## The pipeline at a glance

```mermaid
flowchart LR
    T["Train a policy"] --> W["Save a checkpoint"]
    W --> L["Reload and run<br/>a local toy lap"]
    W --> P["Pin source and weights"]
    P --> D["Official worker<br/>driver:Drive"]
    O["RGB frame, speed<br/>and race observations"] --> D
    D --> A["Steering and target speed<br/>optional pit commands"]

    classDef artifact fill:#d9faf1,stroke:#167875,color:#0c2425
    classDef worker fill:#15263b,stroke:#427398,color:#edf5ff
    class W,P artifact
    class D worker
```

| Stage | Where to look | What it does |
| --- | --- | --- |
| **Train** | [Toy trainer](participants/train.py) · [Training guide](TRAINING.md) | Fit toy weights from scripted steering demonstrations, or follow the guide to train a driver for the Grand Prix. |
| **Check locally** | [Toy model](participants/model.py) · [Simulator adapter](participants/sim_adapter.py) · [Lap runner](participants/practice.py) | Reload toy weights, drive the circular track, and report whether the lap completed. |
| **Package** | [Submission guide](SUBMISSION.md) · [CPU loading example](participants/cpu_safe_loading_example.py) | Pin source and weights separately and load model files from the local weights directory. |
| **Drive** | [Worker entry point](driver.py) · [Default policy loader](participants/worker_policy.py) | Expose `driver:Drive` to the official worker and load one supported checkpoint. |

## Demo

<p align="center">
  <img src="docs/assets/toy-camera.png" alt="Toy simulator camera frame showing a dark curved road with a yellow center stripe, white edges, and green surroundings" width="480"/><br/>
  <sub>A frame from the lap above: the toy model's 96 × 64 RGB input, enlarged without smoothing.</sub>
</p>

## Quick start

<a name="start-here"></a>

### Local toy smoke test

Use Python 3.10 or newer. From the root of this repository:

```sh
python3 -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
python -m participants.selftest
```

The smoke test trains a model, saves and reloads its weights, and drives one lap.
Look for `"valid": true` and `"reason": "completed"`. The test needs no dataset,
cloud account, or model download.

To keep the checkpoint and replay the lap separately:

```sh
python -m participants.train --output toy.weights.json
python -m participants.practice --weights toy.weights.json
```

Toy weights are for the toy track only. This kit does not include the official
simulator, circuit assets, or race operations files.

### Local practice simulator

The [standalone simulator](https://github.com/Zakee47/cognition-grand-prix-sim)
lets you drive a practice lap on Spielberg (Austrian), Silverstone (British),
Spa (Belgian), or Zandvoort (Dutch). From this repository's root, set
`WEIGHTS_DIR` to the directory containing a compatible checkpoint:

```sh
python -m pip install git+https://github.com/Zakee47/cognition-grand-prix-sim.git
gp-sim lap --track spielberg --policy . --weights-dir "$WEIGHTS_DIR"
```

See the simulator README for instructions to train a compatible Rookie checkpoint.
Local public-circuit laps are practice only. Pinned submissions are officially
validated only on the [portal](https://cognition-grand-prix.vercel.app/garage).

To prepare a race driver, start with the [training guide](TRAINING.md#train-for-grand-prix-v1).
Teams arrange their own training compute, local or cloud; the event does not provide training GPUs.

## Hardware and runtime

- **Official environment:** Python 3.12, PyTorch 2.6.0, and CUDA 12.4 (`cu124`). Each practice attempt and qualifying run requests one NVIDIA H100 in an isolated environment. In the race, all drivers share one H100.
- **Time to respond:** 100 ms per action in practice and qualifying, 50 ms in the race. This is the full request and reply, including decoding and sending the response, not just model inference. Rendering is outside that limit.
- **Time to start:** 10 seconds for the portal's preflight check, 15 seconds for practice, qualifying, and racing. Importing your driver, creating it, and loading weights must finish in that time. Setting up the isolated environment does not count toward the limit.
- **Size limits:** Each submitted repository can have up to 100 MiB total and 2,000 files. No file can exceed 25 MiB.

Your driver receives a 320×240 RGB image, speed, and race observations. It
returns steering and target speed, with optional pit commands. See the
[driver inputs and outputs](SUBMISSION.md#official-worker-abi-v1) for fields and units.

## What to submit

In the [team garage](https://cognition-grand-prix.vercel.app/garage), enter:

- **Source:** The GitHub repository root URL and its full 40-character commit SHA.
- **Weights:** The Hugging Face model repository root URL and its own full 40-character commit SHA.

Make both repositories accessible to the organizers. The model repository
can be private, but it must not be gated. Keep weights and secrets out of
the source repository. Check your receipt for the portal's validation result.
Starting from an export? [Commit your source and get its SHA](SUBMISSION.md#local-intake-rehearsal).

The portal loads `driver:Drive`. The default driver loads exactly one of:
`grand-prix.weights.npz`, `rookie.weights.npz`, `track.weights.npz`, or
`toy.weights.json`. The lowercase `driver:drive` remains available for local tools.

You can replace your submission before the cutoff in the
[15-minute practice window](PRACTICE.md#portal-practice). Your latest entry
locks when qualifying starts. Qualifying determines the starting grid.

## Find the right guide

- [Training](TRAINING.md): fit the baseline or build your own driver.
- [Rookie](ROOKIE.md): use road geometry and speed for a small model.
- [Distillation](DISTILLATION.md): train a smaller model from a larger one.
- [Submission](SUBMISSION.md): check the driver interface and package your files.
- [Practice](PRACTICE.md): run in the portal or test on the toy track. See the [toy practice rules](RULES.md) for what counts as a valid local lap.
