# MM/PBSA data — TIGIT–MG1131 generative antibody-design benchmark

Per-replica MM/PBSA binding-energy outputs (gmx_MMPBSA v1.6.3) supporting the manuscript *"The last mile problem in antibody design: benchmarking inverse folding and de novo generative models against computed binding free energies"* (Wang, Cai, Meng, Bastieri, Rigden, Zonta).

## Contents

| Path | Meaning |
|---|---|
| `RFantibody/M{1..60}/cycle{1..10}_BE/FINAL_RESULTS_MMPBSA.dat` | Ten independent replicas per de novo candidate (60 candidates, RFantibody pipeline) |
| `ProteinMPNN/model{1..3}/M{1..20}/configuration/REPOSITORY/cycle{1..10}_BE/FINAL_RESULTS_MMPBSA.dat` | Ten replicas per candidate (20 candidates × 3 backbones); `model1/2/3` = input backbones `bb1/bb2/bb3` |
| `AbMPNN/…` , `AntiBMPNN/…` , `AntiFold/…` | Same layout as ProteinMPNN |

## Units and protocol

- **All energies are reported in kcal/mol** (stated in the header of every `.dat` file).
- Each replica: 5 ns NPT production MD (GROMACS 2023, Amber99SB-ILDN / TIP3P, 310 K); the last 150 frames (3 ns) enter the MM/PBSA calculation.
- Single-trajectory MM/PBSA with the linearized Poisson–Boltzmann solver, ionic strength 0.15 M; ΔG_bind = G_complex − (G_receptor + G_ligand).
- The per-candidate ΔG reported in the manuscript is the arithmetic mean over the ten replicas; the reported standard deviation is the replica-to-replica standard deviation.

## Wild-type references (same protocol, ten replicas each)

| Backbone | ΔG (kcal/mol) |
|---|---|
| bb1 | −71.9 ± 10.9 |
| bb2 | −74.3 ± 5.6 |
| bb3 | −77.8 ± 9.7 |

## Citation

Please cite the manuscript (and the deposited DOI once assigned) if you use this dataset.
