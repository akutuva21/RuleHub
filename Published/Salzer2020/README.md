# Salzer et al. 2020: AvidCAR Combinatorial Antigen Recognition

Rule-based model of monomeric vs. dimeric AvidCAR (avidity-controlled chimeric antigen receptor) binding and phosphorylation for combinatorial antigen recognition and reversible CAR-T control.

## Citation

Salzer B, Schueller CM, Zajc CU, Peters T, Schoeber MA, Kovacic B, Buri MC, Lobner E, Dushek O, Huppa JB, Obinger C, Putz EM, Holter W, Traxlmayr MW, Lehner M. **Engineering AvidCARs for combinatorial antigen recognition and reversible control of CAR function.** *Nature Communications* 11, 4166 (2020).

- **DOI:** [10.1038/s41467-020-17970-3](https://doi.org/10.1038/s41467-020-17970-3)
- **PMID:** [32820173](https://pubmed.ncbi.nlm.nih.gov/32820173/)
- **PMCID:** [PMC7441178](https://pmc.ncbi.nlm.nih.gov/articles/PMC7441178/)
- **Source:** Supplementary Data 4 (`41467_2020_17970_MOESM5_ESM.zip`, original file `Mathematical model_Supplementary Figure 3.bngl`)
- **License:** CC BY 4.0

## Files

- `Salzer2020_AvidCAR.bngl` — Unmodified author-provided BioNetGen model (renamed without spaces from `Mathematical model_Supplementary Figure 3.bngl` for RuleHub/CLI compatibility; generates the 242-reaction network and MATLAB ODE export).

## Compatibility

- BNG2 compatible: yes (242 reactions; `generate_network`, `writeMfile`, and ODE simulation verified)
- BNG3 compatible: yes (ODE trajectories agree with `BNG2.pl` within `max_abs = 6.3e-12`)
- Simulation methods: `ode`
