# Predator–Prey Ecosystem Simulation — Complete Beginner's Guide

**Course:** Modeling & Simulation · 4th year AI Engineering · 2026/2027  
**Group 1 – AI:** Mourad Mostafa Saber, Moumen Mesbah, Zidani Abd El Hamid  
**Supervisor:** Prof. Riadh Hocine  

---

## 1. What Is This Project About? (The Big Picture)

Imagine a forest with **rabbits** (prey) and **wolves** (predators).

- When there are **few wolves**, rabbits eat grass and multiply fast.
- When there are **lots of rabbits**, wolves have plenty of food, so wolves multiply too.
- When there are **too many wolves**, they eat rabbits faster than rabbits are born, so the rabbit population crashes.
- When **rabbits disappear**, wolves run out of food and starve, so the wolf population drops.
- Once **wolves are few again**, the surviving rabbits recover — and the whole loop repeats **over and over**.

We cannot easily run real 50-year forest experiments just to test "what if rabbits reproduced faster?", so we **turn the biology into two math equations** and build an interactive computer simulation to watch and test what happens.

---

## 2. Files in This Folder

| File | What it is |
|---|---|
| `predator-prey-simulation.html` | **The entire web application** in one self-contained file (HTML + CSS + JavaScript + Canvas graphics). Double-click it (or open via a local server) to run the app. |
| `predator-prey-project.md` | The project's **10-slide presentation plan** (Part A) and **written scientific report draft** (Part B). |
| `project-overview.md` | **This guide** — a plain-English walkthrough of the purpose, math, equations, solvers, and code. |

---

## 3. Every Variable and Parameter Explained

In the simulation, we track two populations over time `t`:

- **`R` (or `R(t)`)** = number of **Rabbits** (prey) at time `t`
- **`W` (or `W(t)`)** = number of **Wolves** (predators) at time `t`
- **`t`** = time (just simulation time units — e.g. weeks or months depending on how you interpret the rates)

And there are **5 biological parameters** you can adjust on the **Setup** page:

| Symbol | Name | Plain-English Meaning | Default Value |
|---|---|---|---|
| **`α` (alpha)** | Rabbit growth rate | How fast rabbits reproduce when there are no wolves around. Higher `α` = more baby rabbits. | `1` |
| **`β` (beta)** | Predation rate | How often a meeting between a wolf and a rabbit ends in the rabbit getting eaten. Higher `β` = deadlier wolves. | `0.1` |
| **`δ` (delta)** | Wolf gain rate | How much new wolf growth comes from eating rabbits. Higher `δ` = each caught rabbit turns into more new wolves. | `0.02` |
| **`γ` (gamma)** | Wolf death rate | How fast wolves die naturally when they have no food. Higher `γ` = wolves starve faster. | `0.5` |
| **`K`** | Carrying capacity | Maximum number of rabbits the land/grass can feed. **`K = 0` means "unlimited grass"** (classic model). | `0` |

Plus **initial & simulation settings**:

| Symbol | Name | Plain-English Meaning | Default Value |
|---|---|---|---|
| **`R₀`** | Rabbits at start | How many rabbits exist at `t = 0`. | `40` |
| **`W₀`** | Wolves at start | How many wolves exist at `t = 0`. | `9` |
| **`Δt` (or `h`)** | Time step | How big each jump in time is. Smaller `Δt` = smoother, more accurate math, more steps. | `0.01` |
| **`T`** | Total time | When the simulation stops (`t` goes from `0` to `T`). Total steps `n = round(T / Δt)`. | `60` (`6000` steps) |

---

## 4. The Equations (Explained Piece by Piece)

In calculus, **`dR/dt`** simply means **"how fast `R` is changing right now"** (positive = growing, negative = shrinking, zero = staying flat).

### Equation 1 — Rabbits (`dR/dt`)

```text
dR/dt = α·R·(1 − R/K) − β·R·W
```

*(When `K = 0`, the `(1 − R/K)` part is turned off, so the classic equation is just `dR/dt = α·R − β·R·W`.)*

Read it from left to right:
1. **`+ α·R`**: **Births.** More rabbits (`R`) produce more baby rabbits at rate `α`.
2. **`(1 − R/K)`** *(only when `K > 0`)*: **Food limit.** When `R` gets close to `K` (the grass limit), `1 − R/K` gets close to `0`, slowing rabbit growth down.
3. **`− β·R·W`**: **Predation (getting eaten).** Encounters between rabbits and wolves are proportional to `R × W`. Each encounter has chance `β` of a catch, which *subtracts* rabbits.

### Equation 2 — Wolves (`dW/dt`)

```text
dW/dt = δ·R·W − γ·W
```

Read it from left to right:
1. **`+ δ·R·W`**: **Food & growth.** The same `R × W` meetings that hurt rabbits feed the wolves! `δ` converts those catches into wolf population growth.
2. **`− γ·W`**: **Natural death.** Wolves die off at rate `γ` if there aren't enough rabbits to offset it.

### A Real Worked Example at `t = 0` (Default Values)

Plug in `α = 1, β = 0.1, δ = 0.02, γ = 0.5, K = 0` with `R₀ = 40` rabbits and `W₀ = 9` wolves:

- **Rabbits rate of change:**
  `dR/dt = (1 × 40) − (0.1 × 40 × 9) = 40 − 36 = +4`
  → Rabbits are currently growing by `+4` per unit time (`40` born minus `36` eaten).
- **Wolves rate of change:**
  `dW/dt = (0.02 × 40 × 9) − (0.5 × 9) = 7.2 − 4.5 = +2.7`
  → Wolves are currently growing by `+2.7` per unit time (`7.2` from food minus `4.5` dying).

---

## 5. Why Do We Need Numerical Solvers (Euler & RK4)?

Notice that **`R·W`** sits inside **both** equations:
- To know `R(t)`, you need `W(t)`.
- To know `W(t)`, you need `R(t)`.

Because they are locked together in a nonlinear loop, there is **no simple high-school formula** you can plug `t` into to get `R(t)` directly.

Instead, the computer starts at `t = 0` (`R₀, W₀`) and **walks forward in tiny time steps `Δt` (also written `h`)** to estimate the next values `(R₁, W₁)`, then `(R₂, W₂)`, and so on until `t = T`.

### Method 1: Euler's Method (Simple, 1st Order)

Euler takes the **slope at the start of the step** and assumes the curve travels in a straight line for `Δt`:

```text
R(next) = R + Δt · fR(R, W)
W(next) = W + Δt · fW(R, W)
```

- **With `Δt = 0.05`, `R₀ = 40`, `W₀ = 9`:**
  - `R₁ = 40 + 0.05 × 4 = 40.2`
  - `W₁ = 9 + 0.05 × 2.7 = 9.135`
- **Problem:** Real population curves *bend*. Because Euler only checks the slope once at the beginning and walks straight along the tangent, it overshoots the curve at every turn. Over many cycles, **the loops spiral outward** (artificial error, not real biology!).

### Method 2: Runge–Kutta 4 / RK4 (Accurate, 4th Order)

Instead of guessing with 1 slope, RK4 samples **4 slopes** inside each single step `Δt`:
1. **`k₁`**: slope at the **start** `(R, W)`
2. **`k₂`**: slope at the **midpoint** using `k₁` (`R + Δt/2 · k₁R`, `W + Δt/2 · k₁W`)
3. **`k₃`**: better slope at the **midpoint** using `k₂` (`R + Δt/2 · k₂R`, `W + Δt/2 · k₂W`)
4. **`k₄`**: slope at the **end** using `k₃` (`R + Δt · k₃R`, `W + Δt · k₃W`)

Then it takes a **weighted average** (giving double weight to the two midpoint slopes):

```text
R(next) = R + (Δt / 6) · (k₁R + 2·k₂R + 2·k₃R + k₄R)
W(next) = W + (Δt / 6) · (k₁W + 2·k₂W + 2·k₃W + k₄W)
```

Because it accounts for how the curve bends across the step, RK4 stays tight on the true closed orbit.

---

## 6. Equilibrium, Stability, Period & `H` (The Analysis Panel)

In the **Laboratory** page, the **Analysis** panel reports deeper math about your parameters:

1. **Equilibrium `(R*, W*)`** — the balance point where `dR/dt = 0` and `dW/dt = 0` (neither population changes if you start right on it):
   - `R* = γ / δ` (for defaults: `0.5 / 0.02 = 25`)
   - `W* = (α / β) · (1 − R*/K)` (for `K = 0`: `1 / 0.1 = 10`, so **`E = (25, 10)`**)
   - *Special case:* If `K > 0` and `R* >= K`, there isn't enough grass for wolves to survive; wolves go extinct (`W* = 0`) and rabbits settle at `K` (`(K, 0)`).

2. **Eigenvalues (`λ₁, λ₂`) & Stability** — tells us what happens *near* the equilibrium point:
   - **Center (`K = 0`, `λ = ± i√(αγ)` purely imaginary):** Orbits are closed loops that repeat forever (`(25, 10)` for defaults, `λ ≈ ±0.707i`).
   - **Stable focus (`K > 0`, negative real part):** Carrying capacity dampens the cycles, so populations **spiral inward** and settle at `(R*, W*)` (with `K = 100`, settles at `(25, 7.5)`).
   - **Saddle (`K > 0` with `R* >= K`):** Unstable coexistence; wolves die out.

3. **Theoretical vs. Measured Period**
   - Small loops near equilibrium repeat every `T_theory = 2π / √(αγ)` (`≈ 8.89` for defaults).
   - **Measured period** measures the actual average distance between rabbit peaks `R(t)` as the simulation runs (slightly longer for large swings due to nonlinearity).

4. **Drift of `H` (Conserved Quantity — Solver Accuracy Test)**
   - When `K = 0`, the true solution keeps this mathematical quantity **100% constant**:
     ```text
     H(R, W) = δ·R − γ·ln(R) + β·W − α·ln(W)
     ```
   - Any % change in `H` during the simulation is pure **numerical error**! That's how we prove RK4 (`≈ 0%` drift) beats Euler (large `+` drift).

---

## 7. How to Use the Application (Page by Page)

### 0. Welcome Screen (`#splash`)
- Shows the project title, course, **Group 1 – AI** members, supervisor, and a **live phase portrait** on the right:
  - Faint arrows show the counterclockwise flow field.
  - A pen plots 4 nested closed orbits around `(25, 10)`, then live colored particles glide continuously along them.
  - Hover your mouse over the graph to inspect `(R, W)` and the local direction arrow `(dR/dt, dW/dt)`.
- Click **Start →** to enter the app.

### 1. Setup Page (`Sheet 1 of 3`)
- **Scenario**: Pick one of 5 built-in presets:
  - *Classic cycles* (`RK4`, `Δt = 0.01`, `K = 0`)
  - *Start at equilibrium* (`R₀ = 25, W₀ = 10` — flat lines!)
  - *Euler instability* (`Euler`, `Δt = 0.05` — visibly spirals outward)
  - *Logistic stable spiral* (`K = 100` — spirals inward to `(25, 7.5)`)
  - *Strong predation* (deep drops, near extinction)
- **Parameters, Method (`Euler` / `RK4` / `Compare`), Initial values, Simulation settings**: Edit any slider or number box. Hover over any label for a plain-English tooltip.
- **Preview (`Fig. 0`)**: Redraws live as you change numbers. Notice an extinction warning appears if either species falls below `0.5` individuals.
- Click **Run simulation** to open the Laboratory.

### 2. Laboratory (`Sheet 2 of 3`)
- **2D Ecosystem Stage**: A top-down survey map where **green rabbits** wander, graze, and flee from **red wolves** that patrol and hunt. The agent counts directly follow the ODE solution (`round(R)` and `round(W)`, capped at `400` agents on screen for smooth speed).
- **Playback Strip**: **Play**, **Pause**, **Step** (advance by `0.25` time units), **Reset**, speed buttons (`×0.5`, `×1`, `×2`, `×4`), progress bar, and **Back to setup**.
- **3 Live Charts**:
  - **Fig. 1 — Populations**: `R(t)` and `W(t)` over time (hover for exact values).
  - **Fig. 2 — Phase portrait**: `W` vs `R` loop around the amber equilibrium diamond.
  - **Fig. 3 — Euler against RK4**: Both solvers overlaid with the live gap `ΔR, ΔW`.
- **Analysis**: Equilibrium, eigenvalues, stability class, theoretical vs measured period, and `H` drift.
- **Step-by-step calculations (`.txt`)**: Appears automatically **when the simulation reaches `t = T`**:
  - Shows **Step 0** with the full symbolic equations and substituted numbers, then Steps `1`–`4`, `12` vertical dots, the last `2` steps, and the **FINAL STATE**.
  - In **Compare** mode, click **Euler method** or **Runge–Kutta 4 (RK4)** to switch between their logs.
  - Every completed simulation creates a new `.txt` file tab. Use **Download .txt** or **Copy** anytime, or click **Connect MV2 folder** (when running over `http://localhost` in Chrome/Edge) to auto-save every run's `.txt` file straight into your project folder.

### 3. How It Works (`Sheet 3 of 3`)
Six scroll-driven interactive lessons:
1. **Ecological intuition**: Draws 2 predator–prey cycles separated by a vertical line, then `"… over and over →"`, syncing with the 4-phase cycle table.
2. **The equations**: Highlights each of the 4 terms (`αR(1−R/K)`, `−βRW`, `δRW`, `−γW`) as you scroll or hover.
3. **Why numerical solving**: Animated `R ↔ W` loop through `R·W` showing why no closed formula exists, followed by discrete `Δt` steps.
4. **Euler's method**: Shows tangent steps drifting away from the exact curve with red error bars.
5. **RK4**: Equation lines pop in sequentially on arrival; canvas shows `k₁`–`k₄` blending into the weighted middle line step by step.
6. **Equilibrium and eigenvalues**: Plots orbits around `E` alongside the `Im/Re` eigenvalue plane.

---

## 8. How the Code in `predator-prey-simulation.html` Is Organized

If you open `predator-prey-simulation.html` in an editor, everything is cleanly separated into three parts:

1. **CSS (`<style>`)**: Colors, drafting-paper background grid, responsive layout, splash animations, and calculation-card styling.
2. **HTML (`<body>`)**: Four main containers — `#splash`, `#view-setup`, `#view-lab` (stage + 3 charts + `.analysis` + `#calcLogSec`), and `#view-how` — plus the sticky top bar and footer.
3. **JavaScript (two `<script>` blocks)**:
   - **`<script id="engine">` (`Engine`)**: Pure math with zero DOM access — `deriv`, `equilibrium`, `analysis`, `stepEuler`, `stepRK4`, `stepCalc`, `run`, `sample`, `measuredPeriod`.
   - **`<script id="app">`**:
     - `Sim` & `state` — holds current parameters and simulation arrays.
     - `drawTime`, `drawPhase`, `drawCompare`, `updateAnalysis`, `Ticker` — charts and numeric tickers.
     - `Lab` & `CalcLog` — playback loop, end-of-run detection, Step 0 explanations, `.txt` generation, and file tabs.
     - `Arena` — 2D terrain noise generator + steering behavior for rabbits and wolves.
     - `Splash` — welcome grid, vector field, pen-plotter orbits, and live cursor probe.
     - `How` — scroll-mapped stage animations.
