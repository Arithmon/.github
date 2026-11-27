![Arithmon](https://raw.githubusercontent.com/arithmon/.github/main/assets/arithmon-wide.png)

**A research program exploring whether the constants of nature are counts:**
topological invariants of a compact geometry.

> The dimensionless constants of physics are arithmetic and topological
> invariants of a compact geometry. None of them is a free parameter.

That sentence is the hard core, and it is the only thing that does not move.
The name says the wager in three syllables: from *arithmos* (number) and *-on*
(particle), the number as particle, the particle as number.

**K₇**, formerly GIFT, is the founding framework: the first concrete, dated
answer. It is a declared correspondence: the invariants of a posited compact
G₂-holonomy seven-manifold K₇ with Betti numbers (21, 77), together with
E₈×E₈, are assigned to 33 dimensionless parameters by closed forms. It is
stated with its dictionary, with a register of everything that was set by
choice, and with a decision rule; its arithmetic is machine-checked. It is a
candidate, not a derivation, and no compact manifold with these Betti numbers
is constructed yet. An answer can be revised or refuted. The question remains.

---

### The map in one screen

```text
  Arithmon   the program                  →  are the constants of nature counts?
  K7         the first framework          →  one dated answer: K₇, (21, 77), 33 relations (formerly GIFT)
  Sieve      the anti-numerology test     →  how surprising is that answer?
  Lean       the certified counting layer →  the arithmetic of the test, machine-checked
  Atlas      the map of neighbouring work →  who else stands near the question
  K3         the certified geometry       →  an explicit K3 surface, charts machine-checked
```

### Where the founding framework stands

As of version 3.6 of the framework paper ([10.5281/zenodo.24584099](https://doi.org/10.5281/zenodo.24584099)):

- **33** relations, none with a continuously adjustable parameter; what was set
  by choice is listed in a residue register (R1 to R12)
- Against the most recent data: **23** within 2σ, **2** in tension, **6** excluded
  as exact equalities at more than 3σ and kept as proximities, 1 inside a PDG
  range, 1 with a non-Gaussian profile
- They are not 33 independent tests: three sectors are overdetermined, and
  their relations disagree with one another as exact equalities
- **14** stated axioms (4 literature imports + 10 K3 interval certificates),
  **0** `sorry` in the Lean core; this certifies the arithmetic, not the physics
- **Closeness is not distinctive**: in a preregistered look-elsewhere test, K₇
  reaches 31 of the 33 targets, and 1 085 of 4 159 alternative Betti pairs
  reach as many

### The bets, and where they stand

Each relation is stated as an exact equality and is rejected when its reference
series excludes its value at 3σ. No tolerance is added afterwards.

| Relation | Status against the latest global fit |
|---|---|
| δ_CP = 197° (the phase 2π · 197/360) | within 1σ (NuFIT 6.1) |
| sin²θ₂₃ = 6/11, upper octant | **in tension**: the fit prefers the lower octant; inside its 3σ range |
| sin²θ₁₂ = 4/13 | within 1σ (NuFIT 6.1; JUNO's first result, 0.3092 ± 0.0087); JUNO's six-year precision is about four times tighter |
| Three fermion generations | reproduced, not predicted; rejected by a fourth sequential generation |

In 2025 the δ_CP best fit moved away and the value sat outside 1σ; in late
2025 it moved back. The value did not move between those two entries, the
data did. Both verdicts are recorded, and so is the θ₂₃ one. The full scoreboard
is in [Program](https://github.com/arithmon/program/blob/main/CONFRONTATIONS.md).

### What has already gone against it

A refuted route is a theorem about the territory, so the program publishes its
own negative results rather than burying them.

- (21, 77) is **not** arithmetically privileged at fitting the frozen constants:
  in a blind sweep over 242,064 Betti pairs, about **64%** beat it on the
  discriminating axis. One candidate selection principle, closed.
- The K3-block coefficient 64/77 is a rational **approximation** (0.41 percent,
  basin-dependent), not an exact spectral value. Demoted by the program's own
  interval certification.
- b₂ + b₃ = 98 = dim K₇ × dim G₂ remains **underived**. Until it is derived it
  is an observation, not a principle, and must not be used as one.

### The instruments

- [**K7**](https://github.com/arithmon/k7): the founding framework itself, the
  physics, the papers and the falsification tests.
- [**K7-Lean**](https://github.com/arithmon/k7-lean): its machine-checked formal
  core in Lean 4 (formerly `gift-framework/core`).
- [**K3**](https://github.com/arithmon/k3): certified analytic geometry on an
  explicit K3 surface, a finite holomorphic atlas whose chart domains, transitions
  and branch continuations are machine-checked
  ([10.5281/zenodo.22047469](https://doi.org/10.5281/zenodo.22047469)). No
  Ricci-flat metric is claimed; work toward a certified evaluation of the metric
  is in progress.
- [**Program**](https://github.com/arithmon/program): the charter (hard core,
  heuristics, six fair-play rules, chief among them never fit and never revise a
  frozen prediction), the eight open problems across five axes, and the
  confrontations scoreboard.
- [**Sieve**](https://github.com/arithmon/sieve): the methodology standard for
  the question *how surprising is a claimed exact relation between mathematical
  invariants and measured constants?* **28** dimensionless constants and the
  expression grammars were frozen and deposited on **2026-06-12**, with a dated
  DOI, before any search ran
  ([10.5281/zenodo.20666879](https://doi.org/10.5281/zenodo.20666879)). Four null
  models, calibration on the two historical development poles (Eddington and the
  quantum Hall relation; the frozen rule admits Eddington's 1941 claim as a screen
  survivor, and says so), and a scorecard reusable on any framework, including ours and
  including one built to beat it. The method paper, *Preregistration Requires a
  Decision Rule*, is on [PhilPapers](https://philpapers.org/rec/DELPRA-11) and
  [SSRN](https://doi.org/10.2139/ssrn.7206359)
  ([10.5281/zenodo.21706145](https://doi.org/10.5281/zenodo.21706145)).
- [**Lean**](https://github.com/arithmon/lean): the machine-checked formal layer
  of the Sieve. Certified expression-space counts (the haystack the trials factor
  divides by) and the in-framework-theorem rebate.
- [**Atlas**](https://github.com/arithmon/atlas): the annotated map of adjacent
  work, one precise delta per entry, written so its author would sign it.
- [**MATH-AI**](https://github.com/arithmon/math-ai): the one-command
  verification artifact of *Failure-Driven Verification in Human-AI
  Mathematics: An Explicit K3 Case Study*, accepted as a poster at
  [MATH-AI 2026](https://neurips.cc/virtual/2026/loc/atlanta/workshop/137559) (NeurIPS workshop, Atlanta, non-archival;
  [10.5281/zenodo.23117970](https://doi.org/10.5281/zenodo.23117970)).
- [**Prevol**](https://github.com/arithmon/prevol): audits the declarations a
  computational result carries (provenance, pins, negative controls) and checks
  that they still hold.

### Choose your path

- **You do physics.** The bets above, then the open problems in
  [Program](https://github.com/arithmon/program).
- **You do mathematics.** The certified counts in
  [Lean](https://github.com/arithmon/lean) and the geometry entries in the
  [Atlas](https://github.com/arithmon/atlas).
- **You read with suspicion.** The [Sieve](https://github.com/arithmon/sieve)
  first, then the charter, which states what is never done. Read these before you
  read any claim we make.

Everything above, at full length and on one page, is at
[arithmon.com](https://arithmon.com).

### Standing, honestly

Journal submissions from this work, including the founding framework paper, have so far been declined. A numerical G₂
dataset from this work is cited in *Physics Letters B* **878** (2026) 140566. The Arithmon papers are published
solo and without institutional affiliation, which makes the usual channels slower; that is a
constraint of the territory, not an excuse. Independent reproduction or refutation
is the thing the program most needs and least controls.

Invited remote participant, "DANGER: Data, Numbers, and Geometry" workshop,
Banff International Research Station, April 5 to 10, 2026.

Poster, *Failure-Driven Verification in Human-AI Mathematics: An Explicit K3 Case Study*,
[MATH-AI: The 6th Workshop on Mathematical Reasoning and AI](https://neurips.cc/virtual/2026/loc/atlanta/workshop/137559),
NeurIPS 2026, Atlanta, December 12, 2026 (non-archival).

Contributor, since September 2026, to Observer Patch Holography (OPH), a
neighbouring program led by Bernhard Mueller, and co-author of its flagship
paper: B. Mueller et al., *Observers Who Read Their Universe into Existence:
Finite Consensus, an Executable Observer, and Standard Physics* (2026), [PhilPapers MUEFOC](https://philpapers.org/rec/MUEFOC). The
two programs remain independent; where they meet is told in
[*The Star Twin*](https://arithmon.substack.com/p/the-star-twin).

---

<sub>K₇ (formerly GIFT) is the founding framework of the Arithmon program ·
[arithmon.com](https://arithmon.com) · [PhilPeople](https://philpeople.org/profiles/brieuc-de-la-fourniere) · [contact@arithmon.com](mailto:contact@arithmon.com)</sub>
