# Michael Park

I study Computer Science and Mathematics at Stanford (class of 2030). I prove theorems in mechanism design, check them in Lean 4, and build software for small businesses and hardware teams.

Before Stanford I co-founded Plumb, served as fractional CFO for five startups at the University of Redlands incubator, and ranked 9th in the US in Congressional Debate.

[LinkedIn](https://www.linkedin.com/in/michael-p-6558a4387/) · [mpark30@stanford.edu](mailto:mpark30@stanford.edu)

---

## Research

### Ownership and the Worst-Case Efficiency of Partnership Dissolution

Working paper, sole author · Paper, certificates and Lean proof of the exact constant: [equal-partnership-sharp-constant](https://github.com/AsianJeff2/equal-partnership-sharp-constant) · Earlier bounds at all shares: [partnership-dissolution-lean](https://github.com/AsianJeff2/partnership-dissolution-lean)

Two partners own shares `r` and `1 - r` of an asset. Each knows only their own valuation. When they split up, how much of the maximum possible gain can the best incentive-compatible, individually rational, budget-balanced mechanism guarantee, whatever the two value distributions? Call that worst-case fraction `rho(r)`.

In June 2026, Liu, Qin, Ren and Wang proved `rho = 1/2` when one partner owns everything (bilateral trade). To my knowledge, nobody had studied `rho` at interior ownership shares. My paper finds its value at every share.

**Headline results**

- **Equal partners keep 96.86%.** `rho(1/2) = 0.968579669716...`, enclosed between `968579669716/10^12` and `968579669717/10^12`. No mechanism can promise more, and an explicit family of distributions attains the bound.
- **The value at every share.** `rho(r) = B(min(r, 1 - r))` for all `r` in `[0, 1]`, where `B` is the bound from that same family.
- **Sole ownership is the unique worst structure.** `rho(r) > 1/2` at every interior share, and `rho` falls to 1/2 only as one partner's share approaches 1.

**What I proved and how I checked it**

| Result | Statement | Status |
|---|---|---|
| Exact value at equal shares | `0.968579669716 <= rho(1/2) <= 0.968579669717` | Machine-checked in Lean for laws with bounded supports. Paper proof, computer-assisted, for all laws with finite means. |
| Value at every share | `rho(r) = B(min(r, 1 - r))` | Paper proof, computer-assisted: 283 interval computations, each reproduced by a separately written program. Not machine-checked. |
| Explicit mechanism at equal shares | `rho(1/2) >= 463/500` (92.6%) from a median-split rule mixed with the efficient rule | Paper proof. The last step is an exact integer computation over 3,222 boxes. |
| Median-split rule alone | `rho(1/2) >= 7/8` | Proved by hand and machine-checked |
| Lower bound at every share, with `R = max(r, 1 - r)` | `rho(r) >= 2 sqrt(1 - R) / (1 + sqrt(1 - R))`, using no result on bilateral trade | Machine-checked |
| Shape | `rho` is symmetric about 1/2 and quasi-concave. The second best is concave in the share. | Machine-checked |
| One-half theorem for bilateral trade, and its tightness | `SB >= FB / 2` | Machine-checked for continuous positive densities. To my knowledge, the first machine check of this theorem. |

The proof of the exact value writes the second best as a dual problem that weights each partner's participation constraints by an arbitrary distribution over his types. It then reduces every instance to pairs of two-level distributions and minimizes a function of three variables by interval arithmetic. Lean's kernel evaluates the interval computations of the formal proof, so the formal proof and the paper proof reach the same constant by independent routes.

**Still open:** a proof of the all-shares theorem without computer assistance, and a Lean check at shares other than 1/2.

**The formalization in numbers** (public snapshot of 1 December 2026)

- 124,000 lines of Lean 4 across 373 files, built on mathlib
- 11,050 declarations and 213 headline theorems
- 0 `sorry`, 0 added axioms, 0 `native_decide`. Lean's kernel evaluates every interval computation, one script audits every declaration, and CI runs it on every push.
- Two independent Python programs re-derive the constant in exact integer arithmetic, apart from the Lean proof.

### A Lean 4 library for mechanism design

The paper's formal proofs come from a larger library I am building. It formalizes landmark results in mechanism design and auction theory, each proved in full:

- **Myerson and Satterthwaite (1983):** efficient bilateral trade is impossible, plus the second-best characterization
- **Cramton, Gibbons and Klemperer (1987):** the conditions under which partners can dissolve a partnership with no efficiency loss
- **Krishna and Perry:** efficient mechanism design through generalized VCG
- **Mailath and Postlewaite (1990):** the free-rider theorem for public goods
- **Milgrom and Weber (1982):** revenue ranking of auctions with affiliated signals
- **Chatterjee and Samuelson (1983):** the double auction, including the linear equilibrium that attains the second best under uniform types

The library also records which textbook assumptions the formal proofs turned out not to need.

---

## Builds

### Plumb: cost feedback inside CAD

I co-founded Plumb to show hardware engineers the cost of a design decision while they still have time to change it.

- **Demo V1** (C#): a SOLIDWORKS add-in that itemizes the projected cost of a part in under 1 second. A deterministic local engine computes every number, and the part geometry stays on the engineer's machine.
- **Demo V0** (Python, JavaScript): the first concept test, which analyzes a STEP file and reports cost drivers.

Plumb won 1 of 5 spots in gener8tor's gBeta Inland Empire accelerator, signed its first LOI, and left Demo Day with 10+ prospective customers.

### The Pass Consulting

The Pass Consulting is a production system I am building that lets one consultant run a full client engagement. A governed pipeline turns each engagement into six deliverable types: strategic reports, audits, presentations, data analyses, process maps and project plans.

### ShiftMint

An automated bookkeeping tool for two restaurants. It calculates payroll and categorizes data from the Verona and JK point-of-sale systems. I built it while setting up the back office for a restaurant that grew to $1.2M in annual revenue.

---

## In progress

- **Machine-checking every share.** Lean confirms the exact constant at equal shares. I am extending the formal proof to the all-shares theorem and looking for a proof that needs no computer assistance.
- **Informational Capital Theory of Poker.** A set of axioms and conjectures for no-limit hold'em that treats every exploitative bet as an action that both spends and leaks information about your strategy. It includes a conjectured square-root-of-T law for exploitation. None of it has a proof yet.
- **An optimal F1 car.** I am treating race-car design as a constrained optimization problem and seeing how far the math goes.

---

## Toolbox

Lean 4 and mathlib · Python · C# · JavaScript · LaTeX · Odoo ERP · DCF and financial forecasting models

## Also

- Stanford Pre-Business Association (1 of 37 selected from about 220 applicants)
- 1st in California and 9th in the US in Congressional Debate
- Learning Mandarin, studying no-limit hold'em, losing sleep over fantasy football
