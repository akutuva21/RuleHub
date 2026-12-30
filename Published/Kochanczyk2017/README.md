# Kochańczyk et al. 2017: MAPK Relaxation Oscillations

Rule-based BioNetGen model of the EGF-induced MAPK/ERK signaling cascade (EGFR, SOS, RAS, RAF, MEK, ERK) illustrating how positive feedback (RAS–SOS allosteric activation) coupled with nested negative feedbacks produces relaxation oscillations across EGF doses.

## Citation

Kochańczyk M, Kocieniewski P, Kozłowska E, Jaruszewicz-Błońska J, Sparta B, Pargett M, Albeck JG, Hlavacek WS, Lipniacki T. **Relaxation oscillations and hierarchy of feedbacks in MAPK signaling.** *Scientific Reports* 7, 38244 (2017).

- **DOI:** [10.1038/srep38244](https://doi.org/10.1038/srep38244)
- **PMID:** [28045041](https://pubmed.ncbi.nlm.nih.gov/28045041/)
- **PMCID:** [PMC5206726](https://pmc.ncbi.nlm.nih.gov/articles/PMC5206726/)
- **Source:** Supplementary Data S1 (`41598_2017_BFsrep38244_MOESM67_ESM.zip`, `SuppDataS1_Code_BioNetGen/MAPK.bngl`)
- **License:** CC BY 4.0

## Files

- `Kochanczyk2017_MAPK.bngl` — Author-provided BioNetGen model reproducing the 24-hour ODE trajectories in Fig. 4A (`EGF = 2.6`), Fig. 4B (`EGF = 20`), and Fig. 4C (`EGF = 200`).

## Curation Notes

- **Action wrapper adjustment (non-biological):** The two auxiliary export actions (`writeMfile();` and `writeSBML();`) inside `begin actions` were commented out so the model executes cleanly in both `BNG2.pl` and `BNG3` (where strict SBML export rejects exporting `setParameter("EGF", ...)`-dependent parameter `a1` as a constant). Zero biological rules, species, observables, parameters, or ODE simulation commands were altered.

## Compatibility

- BNG2 compatible: yes (34 species, 65 reactions)
- BNG3 compatible: yes
- Simulation methods: `ode`
