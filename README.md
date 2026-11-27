# SWYNEX-Visualization-and-Interpretation
Visualization and interpretation of gene expression data from GSE66625.

# SWYNEX – Task 3: Visualization and Interpretation

## Dataset Information

- **GEO Accession:** GSE66625
- **Organism:** Homo sapiens
- **Cell line:** NCI-H446 (small-cell lung cancer)
- **Experimental groups:** DMSO control (3 samples) and drug-treated (3 samples)
- **Platform:** GPL16951 – Phalanx Human OneArray

## Objective

The objective of this task was to visualize gene-expression data and interpret the patterns observed across control and drug-treated samples.

## Chart 1: Gene Expression Distribution Boxplot

**File:** `expression_boxplot.png`

### What it shows
- The distribution of expression values across the six samples.
- Differences in median, spread and potential outliers.
- Overall variation in expression measurements between samples.

### What it does not prove
- It does not identify specific differentially expressed genes.
- It does not establish that the drug caused the observed differences.
- It does not demonstrate statistical significance.

## Chart 2: Sample-to-Sample Correlation Heatmap

**File:** `sample_correlation_heatmap.png`

### What it shows
- Pearson correlation between the expression profiles of the six samples.
- The degree of similarity between sample-level expression patterns.
- Potential differences in consistency within and between experimental groups.

### What it does not prove
- Correlation does not establish causation.
- High correlation does not mean samples are biologically identical.
- It does not independently establish differential gene expression or statistical significance.

## Overall Interpretation

The visualizations provide an exploratory overview of the GSE66625 gene-expression dataset. The boxplot summarizes expression-value distributions, while the correlation heatmap evaluates similarity between sample profiles.

These visualizations are useful for understanding data distribution and sample relationships. However, they are not sufficient to establish drug-induced gene-expression changes or identify statistically significant differentially expressed genes. Further gene-level statistical analysis, appropriate normalization assessment and biological validation would be required.

## Limitations

- The dataset contains only three biological samples per group.
- The data are from a microarray platform, not RNA sequencing.
- Probe-level measurements may require annotation before gene-level biological
