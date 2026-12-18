# Research sources — RPO / Clohessy–Wiltshire final project

All links were checked on 2026-12-14. The DOIs were confirmed through Crossref. The NASA reports were confirmed through the NTRS API.
The BibTeX key for each source is given in brackets; the entries are in `references.bib`.

## Start here: the derivation of the CW equations
1. **MIT OCW 16.346 Astrodynamics, Lecture 26** (Battin). Derives the linearized relative-motion equations and gives the closed-form solution.
   https://ocw.mit.edu/courses/16-346-astrodynamics-fall-2008/resources/lec_26 · [`mit16346`]
2. **Carroll, "The Delicate Dance of Orbital Rendezvous"** (arXiv:1908.02592). A readable derivation of the Hill/CW equations, a good fit for a textbook-style report.
   https://arxiv.org/abs/1908.02592 · [`carroll2019`]
3. **Cliff, Virginia Tech AOE 4134 notes on the C-W equations.** A short course handout.
   https://archive.aoe.vt.edu/cliff/aoe4134/c-w.pdf · [`cliffcw`]
4. **Wikipedia: Clohessy–Wiltshire equations.** Use it to check signs and frame conventions. Don't cite it as a primary source.
   https://en.wikipedia.org/wiki/Clohessy%E2%80%93Wiltshire_equations

## Primary and textbook sources (cite these in the report)
5. **Clohessy & Wiltshire (1960), "Terminal Guidance System for Satellite Rendezvous,"** *J. Aerospace Sciences* 27(9):653–658. The original paper.
   https://doi.org/10.2514/8.8704 · [`clohessy1960`]
6. **Curtis, *Orbital Mechanics for Engineering Students*, Ch. 7 "Relative Motion and Rendezvous."** Covers linearization, the CW equations and two-impulse rendezvous, which is your "additional information" piece.
   https://shop.elsevier.com/books/orbital-mechanics-for-engineering-students/curtis/978-0-12-824025-0 · [`curtis2020`]
7. **Fehse, *Automated Rendezvous and Docking of Spacecraft*** (Cambridge, 2003). The standard RPO reference: mission phases, trajectories and safety.
   https://doi.org/10.1017/CBO9780511543388 · [`fehse2003`]
8. **Vallado, *Fundamentals of Astrodynamics and Applications*.** Has a relative-motion section. The errata are free:
   https://celestrak.org/software/vallado/ErrataVer4.pdf · [`vallado2013`]

## NASA technical reports (free, good for motivation and validation)
9. **Goodman, "Introduction to Space Shuttle Rendezvous Guidance, Navigation, and Control"** (JSC-49686, 2009). Real operational use of LVLH relative motion.
   https://ntrs.nasa.gov/citations/20240003182 · [`goodman2009`]
10. **Henderson, "Reference Equations of Motion for Automatic Rendezvous and Capture"** (NASA CR, 1992). Derives the CW equations in the LVLH frame.
    https://ntrs.nasa.gov/citations/19930020463 · [`henderson1992`]
11. **Sparrow & Price, "Derivation of Approximate Equations for Solving the Planar Rendezvous Problem"** (NASA TN D-4670, 1968). Covers where the CW approximation loses accuracy, which is useful for the Conclusion's "complications."
    https://ntrs.nasa.gov/citations/19680019369 · [`sparrow1968`]
12. **Eades, linearized relative-motion solutions for impulsive and fixed-thrust cases** (NASA CR-112113, 1972).
    https://ntrs.nasa.gov/citations/19720023168
13. **Hinkel, Cryan, D'Souza, "Rendezvous and Docking Strategy for Crewed Segment of the Asteroid Redirect Mission"** (2014). A modern Orion RPOD example for the Introduction or Future Work.
    https://ntrs.nasa.gov/citations/20140003570 · [`hinkel2014`]
14. **Texas NEAR lab, glideslope approach notes.** CW-based approach guidance, a possible extension.
    https://sites.utexas.edu/near/files/2017/04/glideslope_v1.pdf

## Context and history (Introduction)
15. **NASA History, "The Spirit of 76: The First Rendezvous in Space"** (Gemini 6A/7, Dec. 1965).
    https://www.nasa.gov/history/55-years-ago-the-spirit-of-76-the-first-rendezvous-in-space · [`nasagemini`]
16. **Smithsonian Air and Space, "World's First Space Rendezvous."**
    https://airandspace.si.edu/stories/editorial/worlds-first-space-rendezvous · [`nasmgemini`]
17. **Woffinden & Geller (2007), "Navigating the Road to Autonomous Orbital Rendezvous,"** *J. Spacecraft and Rockets* 44(4):898–909. A survey of autonomous RPO, good for the broad-to-specific Introduction.
    https://doi.org/10.2514/1.30734 · [`woffinden2007`]

## Math and numerical methods (already in `references.bib`)
- Kreyszig, *Advanced Engineering Mathematics* [`kreyszig2011`]: Laplace, systems, Euler/Heun/RK4.
- Butcher, *Numerical Methods for ODEs*, 3rd ed. [`butcher2016`]: https://doi.org/10.1002/9781119121534
- Boyce, DiPrima & Meade [`boyce2017`]
