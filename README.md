# Phage display NGS analysis

A Python workflow for analyzing peptide enrichment across phage display selection rounds and relating enrichment to biochemical measurements. This portfolio project uses synthetic training data, not unpublished or experimentally measured results.

This project was developed to extend my experimental experience in phage display and protein engineering into computational analysis of NGS data. I learned Python and its scientific libraries and wrote the analysis code myself, with assistance in debugging and final code refinement.

## Objective

Evaluate whether enrichment under a simulated protease challenge is associated with peptide stability and FXIa inhibition potency.

## Workflow

- Inspect and clean peptide count tables, retaining valid zero counts and treating negative counts as missing.
- Normalize counts to reads per million using full sequencing totals.
- Calculate round-specific enrichment and the geometric mean of R3 and R4 challenge/control enrichment.
- Extract sequence composition, cysteine positions, contiguous motifs and approximate net charge.
- Aggregate biochemical replicates and merge with sequence-level enrichment data.
- Visualize enrichment and calculate Pearson and Spearman correlations using paired complete measurements.

## Results (synthetic data)

The simulated selection applies a protease challenge, where peptide enrichment is expected to correlate with peptide stability rather than inhibition potency.

| Comparison | Pearson r | Spearman ρ | n |
|---|---:|---:|---:|
| Geometric enrichment vs half-life | 0.629 | 0.852 | 50 |
| Geometric enrichment vs Ki | 0.153 | -0.105 | 50 |
| R3 vs R4 enrichment | 0.534 | 0.850 | 950 |

The positive correlation between enrichment and half-life indicates that the analysis captures the expected relationship between peptide enrichment using protease treatment and stability. In contrast, enrichment shows little association with inhibition potency (Ki). The correlation between R3 and R4 enrichment indicates consistency across selection rounds.

These results demonstrate the ability of the analysis workflow to recover expected trends in synthetic data. They do not establish biological relationships or predictive performance on experimental datasets.

## Run the analysis

From the repository root, with Python installed:

```bash
python -m pip install -r requirements.txt
jupyter notebook phage_display_analysis.ipynb
```

Run all cells in order. Input CSVs are in `data/`; tables and figures are written to `results/` and `figures/`.

## Development

The analysis was developed as an independent scientific Python training project with AI-assisted instruction, debugging and final code cleanup.
