# Predator–Prey Ecosystem Simulation — Project Content

**Course:** Modeling & Simulation (Modélisation & Simulation) · 4th-year AI Engineering · 2026/2027
**Group:** Group 1 – AI
**Students:** Mourad Mostafa Saber, Moumen Mesbah, Zidani Abd El Hamid
**Professor:** Riadh Hocine

> This file has two parts. **Part A** is the 10-slide presentation (simple English, 10 minutes max). **Part B** is the scientific report (about 15 pages). Items marked `[FILL]` or `[FIGURE]` must be completed from the application.

---

# PART A — PRESENTATION (10 slides)

Rule: max 3 short points per slide, one image per slide, about 1 minute per slide.

## Slide 1 — Title
- **Predator–Prey Ecosystem Simulation**
- Lotka–Volterra model · Euler and Runge–Kutta 4
- Modeling & Simulation · 4th-year AI Engineering · Group 1
- Students: Mourad Mostafa Saber, Moumen Mesbah, Zidani Abd El Hamid
- Professor: Riadh Hocine
- Image: [FIGURE] screenshot of the 2D arena (as background)

## Slide 2 — The Problem
- Rabbits and wolves live in the same place.
- How do their numbers change over time?
- We cannot guess it, so we build a model and simulate it.
- Image: none (or a small rabbit/wolf icon)

## Slide 3 — The Idea
- More rabbits → more food → **more wolves**
- More wolves → more rabbits eaten → **fewer rabbits**
- Fewer rabbits → less food → **fewer wolves** → rabbits grow again
- Image: [FIGURE] circular diagram with 4 arrows (from the "How it works" page)

## Slide 4 — The Model
- Rabbits: **dR/dt = αR − βRW**
- Wolves: **dW/dt = δRW − γW**
- α: rabbit birth rate · β: predation rate · δ: wolf growth from food · γ: wolf death rate
- Image: none (equations only)

## Slide 5 — Why Numerical Methods?
- The term **RW** links both equations.
- R needs W, and W needs R, so there is no simple formula.
- Solution: move forward in small time steps (Δt) on the computer.
- Image: none

## Slide 6 — Euler vs RK4
- **Euler:** one slope per step. Simple, but errors add up.
- **RK4:** four slopes per step, then a weighted average. Much more accurate.
- Same Δt, very different quality.
- Image: [FIGURE] Euler / RK4 step drawing (from the "How it works" page)

## Slide 7 — Equilibrium & Stability (simple)
- **Equilibrium** = the point where nothing changes: R = 25, W = 10.
- Real numbers do not stay there. They **cycle around it**.
- The cycle repeats and does not die out.
- Image: [FIGURE] phase portrait (closed loop around the equilibrium point)

## Slide 8 — Our Application
- Setup page: choose method, parameters, initial values.
- Laboratory page: large 2D ecosystem + live charts.
- How it works page: animated explanation.
- Image: [FIGURE] 3 screenshots (Setup, Laboratory, How it works)

## Slide 9 — Results
- Euler: the cycle grows bigger and bigger (error).
- RK4: the cycle stays almost identical.
- Smaller Δt reduces Euler's error. With K, the cycle fades to a stable point.
- Image: [FIGURE] R(t)/W(t) chart + Euler vs RK4 comparison chart

## Slide 10 — Conclusion (simple)
- We modeled rabbits and wolves with two equations.
- We solved them with Euler and RK4.
- RK4 is the better method.
- Thank you. Questions?
- Image: none

### Speaker plan (10 minutes)
| Slides | Time | Content |
|---|---|---|
| 1–3 | 2 min | problem and idea |
| 4–5 | 2 min | equations and why numerical |
| 6–7 | 2 min | methods and equilibrium |
| 8 | 2 min | **live demo** (Setup → Run → Laboratory) |
| 9–10 | 2 min | results and conclusion |

### Screenshots to take from the app
1. Arena (large stage) · 2. Setup page · 3. Laboratory page · 4. How it works page
5. R(t)/W(t) chart (classic scenario) · 6. Phase portrait · 7. Euler vs RK4 with a large Δt (for example 0.05)

---

# PART B — SCIENTIFIC REPORT (about 15 pages)

*Suggested page budget in brackets. Use 11–12 pt font, 1.15 spacing.*

## Cover page [1 page]
**Predator–Prey Ecosystem Simulation: Mathematical Modeling and Numerical Solution of the Lotka–Volterra System**

Course: Modeling & Simulation · 4th-year AI Engineering · Academic year 2026/2027
Group 1 – AI: Mourad Mostafa Saber, Moumen Mesbah, Zidani Abd El Hamid
Supervisor: Professor Riadh Hocine
Date: December 2026

## Abstract [0.5 page]
This work studies the interaction between a prey population (rabbits) and a predator population (wolves) using the Lotka–Volterra model, a nonlinear system of two ordinary differential equations (ODEs). Because the system has no simple closed-form solution for R(t) and W(t), it is solved numerically with the Euler method and the fourth-order Runge–Kutta method (RK4). We analyze the equilibrium points and their stability with the Jacobian matrix and its eigenvalues, and we compare both solvers through a conserved quantity of the model. An interactive web application was developed to run the simulation, change parameters and initial values, and visualize the populations in a 2D ecosystem together with time-series and phase-portrait charts. Results confirm sustained oscillations, a theoretical period close to 2π/√(αγ), the accumulation of error in Euler's method, and the stabilizing effect of a carrying capacity K.

**Keywords:** Lotka–Volterra, predator–prey, ODE, Euler, Runge–Kutta, stability, simulation.

## Table of contents [0.5 page]
1. Introduction · 2. Biological background · 3. Mathematical model · 4. Equilibrium and stability analysis · 5. Numerical methods · 6. Implementation of the application · 7. Experiments and results · 8. Discussion and limits · 9. Conclusion · References · Appendix

---

## 1. Introduction [1 page]

**1.1 Context.** Simulation replaces direct experiments when a system is too slow, costly or impossible to test in reality. Ecosystems are a classic example: we cannot repeat a real forest experiment many times, but we can simulate it from a mathematical model.

**1.2 Problem statement.** How do the numbers of a prey species and a predator species evolve over time when they interact? Can we predict cycles, equilibrium or extinction?

**1.3 Objectives.**
- Build a mathematical model of predator–prey interaction.
- Solve it numerically with two methods (Euler and RK4) and compare them.
- Analyze equilibrium and stability.
- Develop an interactive 2D simulation application.

**1.4 Report organization.** Sections 2–3 present the biology and the model, Section 4 the analysis, Section 5 the numerical methods, Section 6 the application, and Sections 7–9 the results and conclusions.

## 2. Biological background [1 page]

**2.1 Predator–prey interaction.** A predator (wolf) feeds on a prey (rabbit). The prey needs its own food (grass), assumed unlimited in the basic model.

**2.2 The population cycle.** Observed in nature (for example lynx and hare records): high prey numbers allow the predators to grow, more predators reduce the prey, fewer prey starve the predators, and the prey recover. The cycle repeats with a delay between the two peaks.

**2.3 Historical note.** Alfred Lotka (1925) and Vito Volterra (1926) independently proposed the model studied here. Volterra was motivated by fish catch data in the Adriatic Sea.

## 3. Mathematical model [1.5 pages]

**3.1 Variables.** R(t): number of rabbits (prey). W(t): number of wolves (predators). t: time.

**3.2 Equations.**

```
dR/dt = αR − βRW
dW/dt = δRW − γW
```

**3.3 Meaning of terms.**

| Term | Meaning |
|---|---|
| αR | prey growth (births proportional to prey number) |
| −βRW | predation: encounters (RW) that end in a catch |
| δRW | predator growth thanks to the food eaten |
| −γW | natural death of predators |

**3.4 Parameters.** α: prey birth rate · β: predation rate · δ: predator conversion rate · γ: predator death rate. All positive.

**3.5 Assumptions.** Unlimited prey food, random encounters proportional to RW, no delay, no randomness, no age structure, a closed ecosystem (no migration).

**3.6 Extension with carrying capacity K.** To limit prey growth we use logistic growth:

```
dR/dt = αR(1 − R/K) − βRW
dW/dt = δRW − γW
```

**3.7 Why it is nonlinear.** The product RW makes the system nonlinear, so it cannot be written as dX/dt = AX and has no simple analytical solution R(t), W(t). This is why numerical simulation is needed.

## 4. Equilibrium and stability analysis [2 pages]

**4.1 Equilibrium points.** We set dR/dt = 0 and dW/dt = 0:

```
R(α − βW) = 0
W(δR − γ) = 0
```
- Trivial equilibrium: (0, 0), both species extinct.
- Coexistence equilibrium: **(R\*, W\*) = (γ/δ, α/β)**.

With α = 1, β = 0.1, δ = 0.02, γ = 0.5 we get **(R\*, W\*) = (25, 10)**.

**4.2 Linearization.** Near an equilibrium we replace the nonlinear system by its Jacobian matrix:

```
J = [ α − βW     −βR  ]
    [   δW      δR − γ ]
```

**4.3 At (0, 0):** J = diag(α, −γ). One positive and one negative eigenvalue, so it is a **saddle point (unstable)**. A small number of prey always grows when there are no predators.

**4.4 At (R\*, W\*):**

```
J* = [   0      −βγ/δ ]
     [ δα/β       0   ]
```
Eigenvalues: **λ = ± i√(αγ)**, purely imaginary.

Numerical example: J* = [[0, −2.5], [0.2, 0]], det = 0.5, λ = ± 0.707 i.

**4.5 Interpretation.** Purely imaginary eigenvalues mean a **center**: closed orbits around (R\*, W\*), with oscillations that neither grow nor decay. The small-oscillation period is

```
T ≈ 2π / √(αγ)   (≈ 8.89 time units for the example above)
```
For large oscillations the real period is longer (nonlinear effect). Linearization alone cannot prove the orbits are closed.

**4.6 Conserved quantity.** The system has a first integral:

```
H(R, W) = δR − γ ln R + βW − α ln W = constant
```
Each orbit is a level curve of H, hence closed. H is used in this work as a **test of numerical accuracy**: a good solver keeps H nearly constant.

**4.7 With carrying capacity K.** The coexistence equilibrium becomes R\* = γ/δ, W\* = (α/β)(1 − R\*/K), which exists if K > γ/δ. The Jacobian has trace = −αR\*/K < 0 and determinant = βδR\*W\* > 0, so the equilibrium is **stable** (a stable focus when the eigenvalues are complex). Example: K = 100 gives (25, 7.5), trace = −0.25, det = 0.375, and the oscillations fade out.

[FIGURE] Phase portrait with the equilibrium point (from the app).

## 5. Numerical methods [2.5 pages]

**5.1 Principle.** We write the system as dX/dt = F(X) with X = (R, W). Given X at time t, we advance by a small step Δt to approximate X at t + Δt, and repeat.

**5.2 Euler method.**

```
R(n+1) = R(n) + Δt · (αR − βRW)
W(n+1) = W(n) + Δt · (δRW − γW)
```
Example with R = 40, W = 9, Δt = 0.01: dR/dt = 4 and dW/dt = 2.7, so R = 40.04 and W = 9.027.
- Local error O(Δt²), global error O(Δt) (first-order method).
- One evaluation of F per step.

**5.3 Why Euler fails on this model.** Around the center, Euler's amplification factor per step is |1 + λΔt| = √(1 + αγΔt²) > 1. Each step slightly increases the amplitude, so the orbit **spirals outward** and H drifts. This is an artifact of the method, not of the biology.

**5.4 Runge–Kutta 4 (RK4).** At each step we compute four slopes:

```
k1 = F(Xn)
k2 = F(Xn + Δt/2 · k1)
k3 = F(Xn + Δt/2 · k2)
k4 = F(Xn + Δt · k3)
X(n+1) = Xn + Δt/6 · (k1 + 2k2 + 2k3 + k4)
```
- Global error O(Δt⁴) (fourth-order method).
- Four evaluations of F per step, but far greater accuracy for the same Δt.

**5.4 Comparison.**

| | Euler | RK4 |
|---|---|---|
| Order | 1 | 4 |
| Evaluations per step | 1 | 4 |
| Behavior on the cycle | orbit grows | orbit stays closed |
| Typical use | teaching | simulation |

**5.5 Choice of Δt.** Too large a step causes large errors or negative populations. Too small a step costs computation. We use Δt = 0.01 by default and clamp populations at zero.

**5.6 Verification strategy.** (1) Start at equilibrium: curves must remain flat. (2) Compare measured period with 2π/√(αγ). (3) Compare the drift of H for both methods. (4) Halve Δt and check convergence.

## 6. Implementation of the application [2 pages]

**6.1 Technologies.** A single-page web application in HTML, CSS and JavaScript (Canvas for drawing), with no external simulation library. The solvers are written from scratch.

**6.2 Architecture.**
- **Model module:** the ODE right-hand side (with optional K).
- **Solvers module:** Euler and RK4 step functions.
- **Simulation state:** time, populations, history of (t, R, W) for each method.
- **Renderers:** 2D arena and charts.
- **UI:** Setup, Laboratory and How it works pages.

**6.3 Pages.**
1. **Splash screen:** project title, group and authors.
2. **Setup page:** method (Euler, RK4 or Compare), parameters α, β, δ, γ, K, initial values R₀, W₀, Δt, total time T, playback speed, preset scenarios, and short tooltips explaining each parameter.
3. **Laboratory page:** large 2D ecosystem, three charts (R(t)/W(t), phase portrait, Euler vs RK4), and a compact analysis strip (equilibrium, eigenvalues, stability, period).
4. **How it works:** animated explanation of the model and methods.

**6.4 The 2D ecosystem.** The number of drawn agents follows the ODE solution (round(R) rabbits, round(W) wolves). Rabbits wander and flee, wolves chase. **The ODE solution drives the populations; the 2D motion is only a visualization**, which keeps the mathematics as the core of the project.

**6.5 Preset scenarios.**

| Scenario | α | β | δ | γ | K | R₀ | W₀ | Δt | Method |
|---|---|---|---|---|---|---|---|---|---|
| Classic cycles | 1 | 0.1 | 0.02 | 0.5 | 0 | 40 | 9 | 0.01 | RK4 |
| Start at equilibrium | 1 | 0.1 | 0.02 | 0.5 | 0 | 25 | 10 | 0.01 | RK4 |
| Euler instability | 1 | 0.1 | 0.02 | 0.5 | 0 | 40 | 9 | 0.05 | Euler |
| Logistic stable spiral | 1 | 0.1 | 0.02 | 0.5 | 100 | 40 | 9 | 0.01 | RK4 |
| Strong predation | 0.8 | 0.3 | 0.05 | 0.4 | 0 | 30 | 15 | 0.01 | RK4 |

[FIGURE] Screenshots of the Setup page, the Laboratory page and the How it works page.

## 7. Experiments and results [3 pages]

Run each scenario in the application and fill the measured values.

**7.1 Experiment 1 — Classic cycles (RK4).** Expected: sustained oscillations, with predator peaks lagging behind prey peaks, and a closed orbit around (25, 10).
Measured: prey max `[FILL]`, prey min `[FILL]`, predator max `[FILL]`, measured period `[FILL]` vs theoretical 8.89.
[FIGURE] R(t) and W(t) · [FIGURE] phase portrait.

**7.2 Experiment 2 — Start at equilibrium.** Expected: both populations stay constant at (25, 10). This validates the solver and the equilibrium formulas.
Measured: maximum deviation from (25, 10) with RK4 `[FILL]` and with Euler `[FILL]`.

**7.3 Experiment 3 — Euler vs RK4.** Same parameters and Δt = 0.05 (or larger).
Expected: Euler's orbit grows with time while RK4's stays closed.
Measured: drift of H after t = `[FILL]`: Euler `[FILL]` %, RK4 `[FILL]` %.
[FIGURE] Euler vs RK4 comparison chart.

**7.4 Experiment 4 — Effect of Δt.** Run Euler with Δt = 0.1, 0.05, 0.01, 0.001. Expected: the drift decreases as Δt decreases (first order). Report in a table:

| Δt | Euler drift of H | RK4 drift of H |
|---|---|---|
| 0.1 | `[FILL]` | `[FILL]` |
| 0.05 | `[FILL]` | `[FILL]` |
| 0.01 | `[FILL]` | `[FILL]` |
| 0.001 | `[FILL]` | `[FILL]` |

**7.5 Experiment 5 — Carrying capacity K = 100.** Expected: oscillations fade and the populations converge to (25, 7.5), a stable focus.
[FIGURE] R(t) and W(t) with damping.

**7.6 Experiment 6 — Strong predation.** Expected: deeper population drops, with prey or predators approaching extinction, showing the sensitivity of the system to parameters.

**7.7 Summary table.**

| Experiment | Observed behavior | Matches theory? |
|---|---|---|
| 1 | cycles | `[FILL]` |
| 2 | constant populations | `[FILL]` |
| 3 | Euler drifts | `[FILL]` |
| 4 | drift falls with Δt | `[FILL]` |
| 5 | damped to (25, 7.5) | `[FILL]` |
| 6 | deep drops | `[FILL]` |

## 8. Discussion and limits [1 page]

- **Model limits:** unlimited food (corrected only partly by K), no randomness (a small population can really go extinct by chance), no delay, no space, no age or learning, and a constant predation rate.
- **Neutral stability:** in the basic model, any disturbance moves the system to another orbit and it does not return to the original one. Real ecosystems often show more stable cycles.
- **Numerical limits:** the quality of results depends on the solver and Δt. Euler is not suitable for long simulations.
- **Visualization limit:** the 2D motion is illustrative, not a spatial model of real behavior.
- **Possible improvements:** stochastic (random) version, spatial/agent-based model with real interaction, more species (food chain), adaptive step size, and fitting parameters to real data.

## 9. Conclusion [0.5 page]
We modeled a predator–prey system with the Lotka–Volterra equations, analyzed its equilibrium and stability (a center for the basic model, a stable focus with carrying capacity), and solved it numerically with Euler and RK4. RK4 reproduces the closed cycles accurately, while Euler accumulates error and the orbits spiral outward. The interactive application allows the model to be explored through parameters, scenarios and charts. The project shows how modeling, numerical analysis and visualization work together in simulation.

## References
1. Lotka, A. J. (1925). *Elements of Physical Biology*. Williams & Wilkins.
2. Volterra, V. (1926). Fluctuations in the abundance of a species considered mathematically. *Nature*, 118, 558–560.
3. Strogatz, S. H. (2015). *Nonlinear Dynamics and Chaos* (2nd ed.). Westview Press.
4. Murray, J. D. (2002). *Mathematical Biology I: An Introduction* (3rd ed.). Springer.
5. Butcher, J. C. (2016). *Numerical Methods for Ordinary Differential Equations* (3rd ed.). Wiley.
6. Course material: Modeling & Simulation, 4th-year AI Engineering, 2026/2027.

## Appendix [about 1 page]
**A. Solver code (JavaScript, short extract)**
```js
const f = (R, W) => [a*R*(1 - (K ? R/K : 0)) - b*R*W, d*R*W - g*W];

function euler(R, W, h) {
  const [dR, dW] = f(R, W);
  return [R + h*dR, W + h*dW];
}

function rk4(R, W, h) {
  const [a1, b1] = f(R, W);
  const [a2, b2] = f(R + h/2*a1, W + h/2*b1);
  const [a3, b3] = f(R + h/2*a2, W + h/2*b2);
  const [a4, b4] = f(R + h*a3, W + h*b3);
  return [R + h/6*(a1 + 2*a2 + 2*a3 + a4),
          W + h/6*(b1 + 2*b2 + 2*b3 + b4)];
}
```
**B.** Table of all parameter values used in each experiment.
**C.** Additional screenshots of the application.

---

# CHECKLIST BEFORE EXPORT TO PDF / PPTX
- [ ] Replace every `[FILL]` with measured values from the app.
- [ ] Insert all `[FIGURE]` screenshots with captions ("Figure 1 – …").
- [ ] Check that student names are spelled correctly on the cover and slide 1.
- [ ] Report: 10–15 pages. Presentation: 10 slides, rehearsed under 10 minutes.
- [ ] Test the live demo on the presentation computer.
