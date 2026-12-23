# Kocieniewski & Lipniacki 2026: MAPK/ERK System Regulation

Rule-based model of the MAPK/ERK signaling network encompassing EGFR, SOS, RAS, RasGAP, RAF isoforms (BRAF, CRAF, ARAF), 14-3-3 (FTT) proteins, MEK1/MEK2, ERK, and positive/negative feedback loops.

## Citation

Kocieniewski P, Lipniacki T. **A computational rule-based model of MAPK/ERK system regulation.** *Scientific Reports* 16, 14437 (2026).

- **DOI:** [10.1038/s41598-026-44353-3](https://doi.org/10.1038/s41598-026-44353-3)
- **PMID:** [41865127](https://pubmed.ncbi.nlm.nih.gov/41865127/)
- **PMCID:** [PMC13149509](https://pmc.ncbi.nlm.nih.gov/articles/PMC13149509/)
- **Source:** Supplementary Code S1 (`41598_2026_44353_MOESM1_ESM.zip`)
- **License:** CC BY 4.0

## Files

- `Kocieniewski_Lipniacki_MAPK_ERK_model.bngl` — Author-provided BioNetGen model and two-phase equilibration/stimulation ODE protocol (reproduces Fig. 3a for EGF = 10,000 pg/ml).

## Curation Notes

- **Compatibility fix (non-biological):** In the original supplementary file, the placeholder parameter `EGFs` was declared as `0` in `begin parameters` before being set to `10000` by `setParameter("EGFs", 10000)` in the simulation protocol. Because `Frac = EGFs/(EGFs+EGF_MM)` appears in denominators (`b2a/Frac`, etc.), modern `BNG2.pl` raises an eager division-by-zero error at parse time when `EGFs` is `0`. We initialized the placeholder `EGFs` to `10000` (matching the author's own `setParameter("EGFs", 10000)` action) so the model runs cleanly in both `BNG2.pl` and `BNG3` without altering any biological parameters or simulation trajectories.

## Compatibility

- BNG2 compatible: yes (9,088 generated reactions)
- BNG3 compatible: yes
- Simulation methods: `ode`
