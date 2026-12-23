# Kirsch et al. 2020: JNK/p38 ATF2 Phosphoswitch

Rule-based model of co-regulation of the ATF2 transcription factor phosphoswitch by JNK and p38 MAPKs via docking-motif (DRS/FRS) interactions and multi-site phosphorylation (Thr69, Thr71).

## Citation

Kirsch K, Zeke A, Tőke O, Sok P, Sethi A, Sebő A, Kumar GS, Egri P, Póti ÁL, Gooley P, Peti W, Bento I, Alexa A, Reményi A. **Co-regulation of the transcription controlling ATF2 phosphoswitch by JNK and p38.** *Nature Communications* 11, 5769 (2020).

- **DOI:** [10.1038/s41467-020-19582-3](https://doi.org/10.1038/s41467-020-19582-3)
- **PMID:** [33188182](https://pubmed.ncbi.nlm.nih.gov/33188182/)
- **PMCID:** [PMC7666158](https://pmc.ncbi.nlm.nih.gov/articles/PMC7666158/)
- **Source:** Supplementary Data (`41467_2020_19582_MOESM4_ESM.zip`)
- **License:** CC BY 4.0

## Files

- `Bionetgen_JNK-p38-ATF2_model.bngl` — Unmodified author-provided BioNetGen model and two-phase equilibration/stimulation ODE simulation protocol.

## Compatibility

- BNG2 compatible: yes (48 species, 152 reactions)
- BNG3 compatible: yes (ODE trajectories agree with `BNG2.pl` within `max_rel = 5.3e-7`)
- Simulation methods: `ode`
