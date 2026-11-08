# Data

Raw and generated MRI arrays are not included in this repository because of
their size.

## Source dataset

QSM Consensus Paper Example Data v0.2.1

- DOI: https://doi.org/10.5281/zenodo.7795492
- Acquisition: Siemens Prisma_fit 3T
- Sequence: Monopolar 5-echo GRE

## Generated files

Running `notebooks/01_Load_data.ipynb` creates:

```text
data/processed/
└─ qsm_consensus_siemens_monopolar_complex.npz
```

Running `notebooks/02_Add_noise.ipynb` creates:

```text
data/noisy/
├─ qsm_siemens_monopolar_noise10_seed42.npz
├─ qsm_siemens_monopolar_noise30_seed42.npz
└─ qsm_siemens_monopolar_noise50_seed42.npz
```

These files are excluded from Git.