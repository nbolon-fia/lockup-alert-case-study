# F1 Data Scientist Case Study — Braking & Lock-up Risk

## Contents

- [Problem statement](#problem-statement)
- [The data](#the-data)
- [Key definitions](#key-definitions)
- [The task – Lock-up automated alert model](#the-task--lock-up-automated-alert-model)
- [What to hand in](#what-to-hand-in)
- [Practicalities](#practicalities)

---

## Problem statement

You are a data scientist supporting the Technical Delegates of a GT sprint series. You are working towards enabling a new safety measure to reduce the risk of incidents caused by **brake lock-up**: when the braking force exceeds the grip of the tyre, the wheels stop rotating and slide on the asphalt.

The first exploration was to **report lock-up occurrences** to the delegates. The delegates are now excited about the results and they want to **trigger an alert on the driver's dash**, allowing them to react before they lock up. FIA has hired you to build an automated alert model that predicts imminent brake lock-ups.

---

## The data

You get **25 stints** of sim-racing telemetry from **8 drivers** racing a **BMW Z4 GT3** on the **Barcelona GP circuit**, amounting to about **4.8 hours** of driving.

Each stint is one file, `data/session_XX.parquet`. It starts with `session_id`, `driver_id` and `t_s` (seconds from the start of the stint, on a 50 Hz grid: one row every 0.02 s), followed by the channels of five loggers that record at different rates:

| Logger | Content | Nominal rate |
|---|---|---|
| `driver_inputs` | Throttle, brake, clutch, steering, gear | 50 Hz |
| `chassis` | Speed, RPM, accelerations, rotation rates, wheel speeds, tyre slip ratios, ABS/TC activity | 50 Hz |
| `tyre_loads` | Tyre loads, suspension travel, ride height, loaded radius | 20 Hz |
| `tyre_temps` | Tyre core and surface (inner/middle/outer) temperatures, pressures | 5 Hz |
| `position` | Position on track, lap counter and times, tyres off track, fuel | 10 Hz |

> **IMPORTANT**: channels from the slower loggers only have a value on the row where a new sample **became available** (the first 50 Hz tick at or after the logger recorded it). On all other rows they are empty (NaN). How you handle these gaps is up to you.

> **Tip**: the files can be read with `pandas.read_parquet("data/session_01.parquet")` (requires `pyarrow`), or with any other Parquet reader such as `polars`.

Also included:

| File | Purpose |
|---|---|
| `data/sessions.csv` | One row per stint: anonymised session and driver, number of laps (including partial out- and in-laps), duration |
| `data_dictionary.csv` | Every channel with the logger it comes from, its unit, nominal rate and, where useful, how it is computed (e.g. the tyre slip ratio) |


> **Data source:** Assetto Corsa Gym (A. Remonda et al., *"A Simulation Benchmark for Autonomous Racing with Large-Scale Human Data"*, NeurIPS 2024 Datasets and Benchmarks), licensed CC BY 4.0. The data was resampled, split and anonymised for this exercise.

---

## Key definitions

### Tyre slip ratio

$$
\text{slip}_* = \frac{\omega_* \cdot R_0 - v}{v}
$$

where:

- $\omega_*$ is `wheel_angular_speed_*`, in rad/s where `*` can be any of the wheels (FR for front right, RL for rear left)
- $R_0$ is the unloaded tyre radius (0.340 m)
- $v$ is `ground_speed` in m/s

The slip ratio characterises the speed of a tyre surface relative to the speed of the car:

| Slip ratio | Meaning | Example |
|---|---|---|
| ≈ 0 | The tyre has full adherence to the track and does not slip | Steady driving |
| > 0 | The tyre spins faster than the car is moving | Burnout / wheelspin |
| < 0 | The tyre spins slower than the car is moving | Brake lock-up |

### Brake lock-up

A **brake lock-up** is when the front axle has **at least one front wheel (FL or FR) with a slip ratio below −60% (negative) for at least 0.2 s without interruption**.

Some negative slip is acceptable: it is part of braking at the limit and is deemed recoverable. Full lock-ups are much riskier.

Additional conditions:

- **Either front wheel**: the lock-up continues as long as FL *or* FR is below −60%, even if the locked wheel switches from one side to the other.
- **Start time**: the lock-up starts at the first sample below −60%.
- **Speed**: the car must be above 30 km/h at the start of the lock-up (it may slow down below 30 km/h during it).
- Every lock-up counts as a separate event, even when it follows shortly after a previous one.

Every stint includes two label columns, computed with the definition above:
- `lockup_start`: a lock-up starts at this timestamp.
- `target`: a lock-up starts within the next 0.5 s (strictly after *t*, up to *t* + 0.5 s).

These labels are **authoritative**: use `target` as the reference label for your task. You do not need to re-derive them from the slip ratios.

---

## The task – Lock-up automated alert model

Build a model that decides whether to **raise an alert (1/0) because a brake lock-up will start within the next 0.5 s**.

### What we ask

| Topic | Expectation |
|---|---|
| **Models** | At least two approaches (one can be a simple baseline, e.g. a heuristic or simple model). |
| **Inputs** | Any channel may be used, including the slip ratios. Tell us which inputs you chose, which you left out, and why. |
| **What to predict** | At time *t*, an alert decision (1/0): will a brake lock-up start within the next 0.5 s? |
| **When to predict** | Speed above 30 km/h. Below this speed the slip ratio is not well-defined. |
| **Validation** | Must reflect performance on drivers the model has not seen. |
| **Interpretation** | A short paragraph on the main drivers of lock-up risk according to your model, and the limits of that explanation. |
| **Delivery** | The code reflecting your data exploration, and that trains and evaluates your selected model end-to-end. |

---

## What to hand in

- **Code**: provide access to a git repository with the code and any relevant artifacts. The code must run end-to-end from a clean `git clone` in an environment created from scratch. Document the setup and run steps.
- **Write-up**: a section in your repository's README is enough. Bullet points are fine. Cover your metric choice, your assumptions, your results and what you would do next. Polish is not assessed: we care about the reasoning.

---

## Practicalities

- **Deadline:** 8 December, 23:59 CET at the latest.
- **Effort**: we ask you to not spend more than a total of 4 hours of work on the assignment. A focused, well-argued submission is better than broad coverage. This facilitates a fair comparison across submissions. If you feel curious about the task and decide to spend a bit more time, we encourage you to share the real time you use to produce the shared results.  
- **Tools:** use Python and any open-source libraries you like.
- **AI assistants** are allowed, but be transparent about their use. In the follow-up interview you will walk us through your code and run it live, so make sure you understand everything you submit.
- **Open questions:** some parts of this take-home are deliberately left open, for example how to measure whether an alert model is good, or which constraints a real-time alert puts on the model. This is intentional: there is no single expected answer. We value how you frame these choices for the problem, the assumptions you make and how you justify them, more than any particular score. State your assumptions explicitly in your submission. Contact us only for technical issues (access rights, etc.).


Good luck and we hope you have fun! 

The Data Intelligence Team.