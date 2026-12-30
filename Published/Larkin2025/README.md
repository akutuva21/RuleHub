# Larkin et al. 2025: Eastern Equine Encephalitis Virus Replication

Mechanistic BioNetGen model of the intracellular replication lifecycle of Eastern equine encephalitis virus (EEEV) in a susceptible host cell, capturing receptor binding and endocytosis, genome uncoating, non-structural and structural polyprotein translation, replication spherule RNA synthesis, capsid assembly, and infectious virion (PFU) / virus-like particle (VLP) export.

## Citation

Larkin CI, Dunn MD, Shoemaker JE, Klimstra WB, Faeder JR. **A detailed kinetic model of Eastern equine encephalitis virus replication in a susceptible host cell.** *PLOS Computational Biology* 21(6), e1013082 (2025).

- **DOI:** [10.1371/journal.pcbi.1013082](https://doi.org/10.1371/journal.pcbi.1013082)
- **PMID:** [40465541](https://pubmed.ncbi.nlm.nih.gov/40465541/)
- **PMCID:** [PMC12136344](https://pmc.ncbi.nlm.nih.gov/articles/PMC12136344/)
- **Source:** [LarkinIt/EEEV-Replication-Model](https://github.com/LarkinIt/EEEV-Replication-Model) (`models/model.bngl`)
- **License:** MIT (code repository) / CC BY 4.0 (article)

## Files

- `Larkin2025_EEEV.bngl` — Unmodified author-provided BioNetGen model (`models/model.bngl`) with 24-hour CVODE ODE simulation protocol (`t_end = 24` h, `n_steps = 4800`).

## Compatibility

- BNG2 compatible: yes (36 species, 60 reactions, 13 functions)
- BNG3 compatible: yes
- Simulation methods: `ode`
