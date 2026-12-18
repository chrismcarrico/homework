# SPCE 5005 Final Project — LaTeX template

Report template following `SPCE5005_FinalProject_F25.pdf`: a textbook-style
derivation and solution of an ODE (or system of ODEs) for a physical application,
with an analytical method and at least one numerical method compared.

## Build

```sh
make             # build carrico_spce5005_final.pdf in the texbuilder:0.1.0 container
make clean       # remove build/ and the PDF
make help        # list targets
```

The container image comes from `~/Source/texbuilder` (`make build` there). If you have a
local TeX install, running `latexmk` directly also works and uses `.latexmkrc`.

Before submitting, set `\showtodosfalse` in `carrico_spce5005_final.tex` to hide
every red `\TODO{}` note. Then search the text for any `TODO` left in titles,
captions or tables.

## Layout

| File | Contents |
|---|---|
| `carrico_spce5005_final.tex` | Preamble, title metadata (`\reporttitle`, `\term`), abstract, section includes |
| `sections/introduction.tex` | Broad field → specific problem → motivation → roadmap |
| `sections/background.tex` | Derivation, ODE, ICs + parameter table, analytical method, numerical methods, error metrics |
| `sections/results.tex` | Analytical solution, numerical results, error figures + table, derived quantity, pros/cons table |
| `sections/conclusion.tex` | Standalone overview, significance, complications, future work |
| `references.bib` | IEEE (`IEEEtran`) bibliography; seeded with Kreyszig, Boyce & DiPrima, Butcher |
| `figures/` | Put plots here (PDF preferred). Missing files show a placeholder box so the document still compiles |

Note: the repo-root `.gitignore` ignores `*.png`, so export figures as PDF, or
add an exception, if they need to be committed.

## Rubric checklist

- [ ] Introduction goes broad → specific and motivates the problem (`introduction.tex`)
- [ ] ODE derived from physics, with initial conditions defined and justified (`background.tex` §Model, §Initial Conditions)
- [ ] Theory for every tool used, presented before the results (`background.tex`)
- [ ] Analytical solution worked in full, e.g. Laplace (`results.tex` §Analytical Solution)
- [ ] At least one numerical method, shown in detail (`results.tex` §Numerical Solution)
- [ ] Error of each numerical method calculated against the analytical solution (§Error Analysis, Table 2)
- [ ] Extra information derived from the solution, the "time of death" analog (§Information Derived)
- [ ] Pros and cons of the methods discussed (§Comparison of Methods, Table 3)
- [ ] Conclusion readable on its own; covers significance, complications and future work
- [ ] Equations centered and numbered on the right (use `equation`/`align`; never `$$`)
- [ ] Every figure and table has a caption and label and is referenced in the text (`\cref{}`)
- [ ] In-text citations with an IEEE-style reference list
- [ ] Problem complex enough: not an overly simple ODE or only the easiest methods
