# GBM Necroptosis — Computational Analysis Pipeline

**Manuscript**: Vaddi P, Zhuang Y, Liu L, Ingersoll S, Lee S, Gao B, Van Bokhoven A, Harris BT, Pine SR, Sabaawy HE.  
"Tumor Associated Neutrophils Extend NETs To Spatially Drive Necroptosis In Glioblastoma."  
*Neuro-Oncology* (manuscript under revision)

**Repository**: https://github.com/SabaawyLab/GBM-necroptosis-CosMx  
**PI**: Hatim E. Sabaawy, MD PhD — University of Colorado Anschutz Medical Campus  
**Biostatistician**: Yonghua Zhuang, PhD — Cancer Center BBSR, University of Colorado Anschutz

---

## Repository Structure

```
├── 01_preprocessing/
│   └── 01_CosMx_preprocessing_QC_integration.Rmd
│       QC filtering, SCTransform normalization, Seurat CCA integration
│       → produces annotated Seurat object used by all downstream steps
│
├── 02_cell_typing/
│   └── 02b_TypeInv_TypeNec_classification_and_markers.Rmd
│       Louvain clustering; cell annotation with HES marker panel, LLM-assisted
│       curation, and expert review; TypeInv (Egfr+Sox9) and TypeNec (Erbb3)
│       composite score classification; Wilcoxon FindMarkers DEG
│       → 22-cluster annotation (Tables S7–S8), Figures 5A–H, 6A–H,
│         Supplementary Figures 10–12, 17–19
│
├── 03_spatial_analysis/
│   └── 03_spatial_visualization.Rmd
│       Spatial cell maps, FOV-level visualization, transcript-level overlays
│       → Figures 5C, 5F–H, Supplementary Figures 13–15
│
├── 04_tumor_markers/
│   └── 04_tumor_specific_markers_TME.Rmd
│       TME marker expression in glioma clusters 1 and 3 (TypeInv vs TypeNec)
│       → Figure 5D, Supplementary Figures 11–12
│
└── data/
    └── marker_panels/
        HES marker panel used for cell type annotation (Tables S7–S8)
```

---

## System Requirements

- **R** ≥ 4.4
- **Seurat** v5 — set `options(Seurat.object.assay.version = "v5")` before loading objects
- **RStudio** recommended for knitting `.Rmd` files

### Required R Packages

```r
# Single-cell analysis
install.packages("Seurat")          # v5
BiocManager::install("SingleCellExperiment")

# Data manipulation & visualization
install.packages(c("tidyverse", "patchwork", "ggrepel", "viridis",
                   "pheatmap", "openxlsx", "readxl", "data.table",
                   "kableExtra", "here"))
```

---

## Data Availability

| Dataset | Source | Usage |
|---------|--------|-------|
| Mouse CosMx SMI (59,099 cells, 16 brain sections) | Institutional (contact H. Sabaawy) | Scripts 01–04 |

**Note**: Mouse CosMx Seurat objects cannot be shared publicly due to data use agreements. Processed aggregate expression matrices for the 22 annotated clusters are available upon reasonable request to the corresponding author (Hatim.Sabaawy@cuanschutz.edu).

---

## Reproducibility Notes

- Scripts 01–04 require the mouse TMA CosMx Seurat object. Set working directory to the project root containing `Hatim_mouse_TMA_CosMx2_*/`.
- Cell type annotations are loaded from `Final_Cluster_Annotation_HES_LLM.xlsx` (available upon request with the Seurat object).
- All `.Rmd` files can be rendered with `rmarkdown::render()` or knitted in RStudio.
- Run scripts in numbered order; each step saves `.RDS` objects consumed by the next.

---

## Citation

If you use this code, please cite:

> Vaddi P, Zhuang Y, Liu L, et al. Tumor Associated Neutrophils Extend NETs To Spatially Drive Necroptosis In Glioblastoma. *Neuro-Oncology* (manuscript under revision)

---

## Contact

- Computational methods: Yonghua Zhuang — Yonghua.Zhuang@CUAnschutz.edu
- Scientific questions: Hatim Sabaawy — Hatim.Sabaawy@cuanschutz.edu
