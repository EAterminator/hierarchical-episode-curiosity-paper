# Hierarchical Episode Control in Human Self-Directed Learning — CogSci Paper

**Title:** *Is Learning Progress a Driver of Curiosity or a Consequence of Sustained Engagement? Evidence for Hierarchical Episode Control in Human Self-Directed Learning*

## Contents

- `main.tex` — Camera-ready 6-page (+ APA 7th references) double-blind CogSci submission manuscript using official `cogsci.sty` 2-column geometry (`0.75 in` L/R, `1.0 in` T/B, `0.25 in` columnsep, 10pt Times), Abstract = 145 words ($\le 150$), 0 lint errors, 100% cross-checked against verified JSON outputs.
- `figures/` — 4 publication-grade vector PDF and 300 DPI PNG figures generated 100% from JSON outputs:
  - `fig1_reproduction_and_factorial.{pdf,png}` — Exact $N=365$ Ten et al. (2021) reproduction, full factorial persistence decomposition (AIC/BIC/nested HAC score/5-fold Block-CV), and White–Newey–West score variance inflation $B/A = (\mathrm{Var}(s)/A)\cdot\kappa_s$.
  - `fig2_5world_recovery.{pdf,png}` — Five-world individual specificity/sensitivity benchmark ($N=160$/world) motivating hierarchical leave-hazard inference (55.6% sensitivity in LP-driven staying vs. 1.2% for flat `+prev` BIC $\ge 6$; 1.9–4.4% Zero-LP FPR), plus $N=177$ cohort validation showing controlling `last_cor` recovers true multi-trial Signed LP without bias.
  - `fig3_two_layer_confound.{pdf,png}` — Six-architecture 5-fold held-out human CV ($N=365$), two-layer leave-hazard disentanglement (Signed LP $-1.16 \to -0.26, p=.260$ in IG and $-0.94 \to -0.11, p=.540$ overall once immediate `last_cor` WSLS is controlled; Lose-Shift, Mastery, and Stuck Plateau triggers robust), and conditional next-episode switch-target weights.
  - `fig4_generative_ppc_and_positive_ctrl.{pdf,png}` — Closed-loop 250-trial generative posterior predictive checks (`M0` collapses to 27.3% stay / 182 switches vs. zero-LP `M4a` reproducing 97.8% stay / 5 switches / 26-trial runs) and Gershman (2018) Exp. 2 cross-study positive control ($N=44$, directed `RU` and random `V/TU` exploration remain intact under `+prev`).

## Compiling

Upload `main.tex` and the `figures/` directory directly to Overleaf (or run `pdflatex main.tex` twice locally). No external `.bib` file is required.

## Companion Code Repository

Reproducible analysis scripts, simulations, and verified JSON outputs are available in `hierarchical-episode-curiosity-code`.
