# Phage display NGS analysis

A Python workflow for analyzing peptide enrichment across phage display selection rounds and relating enrichment to biochemical measurements. This portfolio project uses **synthetic training data**, not unpublished or experimentally measured results. This project was developed to extend my experimental experience in phage display and protein engineering into computational analysis of NGS data using Python.

## Objective

Evaluate whether enrichment under a simulated protease challenge is associated with peptide stability and FXIa inhibition potency.

## Workflow

- Inspect and clean peptide count tables, retaining valid zero counts and treating negative counts as missing.
- Normalize counts to reads per million using full sequencing totals.
- Calculate round-specific enrichment and the geometric mean of R3 and R4 challenge/control enrichment.
- Extract sequence composition, cysteine positions, contiguous motifs and approximate net charge.
- Aggregate biochemical replicates and merge with sequence-level enrichment data.
- Visualize enrichment and calculate Pearson and Spearman correlations using paired complete measurements.

## Results

After cleaning, 995 peptide records remain; 50 have matching biochemical measurements. In this simulated dataset, geometric enrichment is associated with half-life (Pearson r = 0.629; Spearman rho = 0.852), but shows little association with Ki (Pearson r = 0.153; Spearman rho = -0.105). R3 and R4 enrichment have Pearson r = 0.534 and Spearman rho = 0.850 (950 paired observations).

![Enrichment versus half-life](figures/enrichment_vs_half_life.png)

These associations describe the synthetic dataset only. They do not establish predictive performance on real experiments or causality. Zero denominators are treated as missing; log plots exclude nonpositive values. Motif list differences are descriptive rather than formal motif enrichment tests. Constant sequence features have undefined correlations. The composition comparison plot and final candidate ranking are outside the completed scope.

## Run the analysis

From the repository root, with Python installed:

```bash
python -m pip install -r requirements.txt
jupyter notebook phage_display_analysis.ipynb
```

Run all cells in order. Input CSVs are in `data/`; tables and figures are written to `results/` and `figures/`.

## Development

The analysis was developed as an independent scientific Python training project with AI-assisted instruction, debugging and final code cleanup.
