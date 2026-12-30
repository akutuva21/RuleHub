# Chattaraj & Loew 2023: Multivalent Condensation Solubility Product

Network-free stochastic rule-based models of multivalent polymer condensation (pentavalent `poly_A` and `poly_B` molecules with 25 reversible pairwise site-binding rules) demonstrating that the maximum solubility product defines the phase-separation threshold.

## Citation

Chattaraj A, Loew LM. **The maximum solubility product marks the threshold for condensation of multivalent biomolecules.** *Biophysical Journal* 122(9), 1678–1690 (2023).

- **DOI:** [10.1016/j.bpj.2023.03.036](https://doi.org/10.1016/j.bpj.2023.03.036)
- **PMID:** [36987392](https://pubmed.ncbi.nlm.nih.gov/36987392/)
- **Source:** [achattaraj/maximal_Solubility_product](https://github.com/achattaraj/maximal_Solubility_product) (`NFsim/test_dataset/`)
- **License:** MIT

## Files

| File | Description |
| --- | --- |
| `FTC_A5_B5_30uM.bngl` | Unmodified author-provided pentavalent `poly_A` + `poly_B` clustering model at 30 µM (300 molecules each, `writeXML()` action for NFsim). |
| `FTC_A5_B5_60uM.bngl` | Unmodified author-provided pentavalent `poly_A` + `poly_B` clustering model at 60 µM (600 molecules each, `writeXML()` action for NFsim). |

## Compatibility

- BNG2 compatible: yes (`writeXML()` for NFsim; 25 reversible binding rules, infinite polymer network)
- Native NFsim compatible: yes
- BNG3 compatible: yes (`writeXML()` and in-process `NFnext` network-free simulation)
- Simulation methods: `nf`
