# Papers for R Spatial Transcriptomics Workflows
# R 空间转录组流程参考论文

This file collects papers that are useful when choosing R methods. It is not a complete bibliography.

本文件收集选择 R 方法时最常用的一组论文，并不是完整书目。

## Table of Contents / 目录

- [Reviews and best-practice papers / 综述与最佳实践](#reviews)
- [Foundational technology papers / 技术基础论文](#foundational-technologies)
- [R method papers / R 方法论文](#method-papers)
- [Reading order / 建议阅读顺序](#reading-order)

<a id="reviews"></a>

## Reviews and Best-Practice Papers / 综述与最佳实践

| Topic | Paper | Why read it / 阅读价值 |
|---|---|---|
| Field overview | [Exploring tissue architecture using spatial transcriptomics](https://doi.org/10.1038/s41586-021-03634-9) | High-level map of spatial technologies and analysis tasks. / 了解空间技术和分析任务全景。 |
| Computational challenges | [Computational challenges and opportunities in spatially resolved transcriptomic data analysis](https://doi.org/10.1038/s41467-021-25557-9) | Useful for pitfalls and method categories. / 适合理解方法分类和常见陷阱。 |
| Statistical methods review | [Statistical and machine learning methods for spatially resolved transcriptomics data analysis](https://doi.org/10.1186/s13059-022-02653-7) | Good bridge from statistics to workflows. / 从统计建模到实际流程的衔接较好。 |
| Bioconductor workflow | [Orchestrating Spatially-Resolved Transcriptomics Analysis with Bioconductor](https://lmweber.org/OSTA/) | Practical R/Bioconductor tutorial. / R/Bioconductor 实操路线。 |
| Deconvolution benchmark | [A comprehensive benchmarking with practical guidelines for cellular deconvolution of spatial transcriptomics](https://doi.org/10.1038/s41467-023-37168-7) | Helps choose RCTD, CARD, SPOTlight, SpatialDWLS, and related tools. / 辅助选择反卷积工具。 |
| Platform benchmark | [Benchmarking of spatial transcriptomics platforms across six cancer types](https://www.biorxiv.org/content/10.1101/2024.05.21.593407v2) | Platform-level differences matter before method choice. / 先理解平台差异再选方法。 |

<a id="foundational-technologies"></a>

## Foundational Technology Papers / 技术基础论文

| Technology | Paper |
|---|---|
| Spatial Transcriptomics / Visium predecessor | [Visualization and analysis of gene expression in tissue sections by spatial transcriptomics](https://doi.org/10.1126/science.aaf2403) |
| Slide-seq | [Slide-seq: A scalable technology for measuring genome-wide expression at high spatial resolution](https://doi.org/10.1126/science.aaw1219) |
| Slide-seqV2 | [Highly sensitive spatial transcriptomics at near-cellular resolution with Slide-seqV2](https://doi.org/10.1038/s41587-020-0739-1) |
| Stereo-seq | [Spatiotemporal transcriptomic atlas of mouse organogenesis using DNA nanoball-patterned arrays](https://doi.org/10.1016/j.cell.2022.04.003) |
| MERFISH | [Spatially resolved, highly multiplexed RNA profiling in single cells](https://doi.org/10.1126/science.aaa6090) |
| STARmap | [Three-dimensional intact-tissue sequencing of single-cell transcriptional states](https://doi.org/10.1126/science.aat5691) |

<a id="method-papers"></a>

## R Method Papers / R 方法论文

| Method | Paper |
|---|---|
| [Giotto](https://doi.org/10.1186/s13059-021-02286-2) | [Giotto, a toolbox for integrative analysis and visualization of spatial expression data](https://doi.org/10.1186/s13059-021-02286-2) |
| [BayesSpace](https://doi.org/10.1038/s41587-021-00935-2) | [Spatial transcriptomics at subspot resolution with BayesSpace](https://doi.org/10.1038/s41587-021-00935-2) |
| [SPARK](https://doi.org/10.1038/s41592-019-0701-7) | [Statistical analysis of spatial expression patterns for spatially resolved transcriptomic studies](https://doi.org/10.1038/s41592-019-0701-7) |
| [SPARK-X](https://doi.org/10.1186/s13059-021-02404-0) | [Non-parametric modeling of spatial transcriptomics data for spatially variable gene detection](https://doi.org/10.1186/s13059-021-02404-0) |
| [nnSVG](https://github.com/lmweber/nnSVG) | [Scalable identification of spatially variable genes using nearest-neighbor Gaussian processes](https://github.com/lmweber/nnSVG) |
| [SpaGene](https://doi.org/10.1101/gr.276851.122) | [Scalable and model-free detection of spatial patterns and colocalization](https://doi.org/10.1101/gr.276851.122) |
| [RCTD / spacexr](https://doi.org/10.1038/s41587-021-00830-w) | [Robust decomposition of cell type mixtures in spatial transcriptomics](https://doi.org/10.1038/s41587-021-00830-w) |
| [C-SIDE](https://doi.org/10.1038/s41592-022-01576-2) | [A statistical method to uncover cell type-specific gene expression changes in spatial transcriptomics](https://doi.org/10.1038/s41592-022-01576-2) |
| [CARD](https://doi.org/10.1038/s41587-022-01273-7) | [Spatially informed cell-type deconvolution for spatial transcriptomics](https://doi.org/10.1038/s41587-022-01273-7) |
| [SPOTlight](https://doi.org/10.1093/nar/gkab043) | [SPOTlight: seeded NMF regression to deconvolute spatial transcriptomics spots](https://doi.org/10.1093/nar/gkab043) |
| [STdeconvolve](https://doi.org/10.1038/s41467-022-30165-7) | [Multi-resolution characterization of cell types in spatial transcriptomics data](https://doi.org/10.1038/s41467-022-30165-7) |
| [PRECAST](https://doi.org/10.1038/s41467-023-35947-w) | [Probabilistic embedding, clustering, and alignment for integrating spatial transcriptomics data with PRECAST](https://doi.org/10.1038/s41467-023-35947-w) |
| [BASS](https://doi.org/10.1186/s13059-022-02734-7) | [BASS: multi-scale and multi-sample analysis for spatial transcriptomic studies](https://doi.org/10.1186/s13059-022-02734-7) |
| [BANKSY](https://doi.org/10.1038/s41588-024-01664-3) | [BANKSY unifies cell typing and tissue domain segmentation for scalable spatial omics data analysis](https://doi.org/10.1038/s41588-024-01664-3) |
| [MISTy](https://doi.org/10.1186/s13059-022-02663-5) | [Explainable multiview framework for dissecting spatial relationships from highly multiplexed data](https://doi.org/10.1186/s13059-022-02663-5) |
| [CellChat](https://doi.org/10.1038/s41467-021-21246-9) | [Inference and analysis of cell-cell communication using CellChat](https://doi.org/10.1038/s41467-021-21246-9) |
| [SpaTalk](https://github.com/ZJUFanLab/SpaTalk) | [Spatially resolved transcriptomics deconvolutes ligand-receptor-mediated cell-cell communication](https://github.com/ZJUFanLab/SpaTalk) |

<a id="reading-order"></a>

## Reading Order / 建议阅读顺序

1. Start with Rao et al. and the computational challenges review to understand what questions spatial data can answer.
2. Read OSTA if you plan to use Bioconductor containers.
3. Pick method papers by task: SVG, deconvolution, domains, neighborhoods, communication, or integration.
4. Check benchmark papers before claiming that one method is generally best.

1. 先读 Rao 等综述和 computational challenges 综述，明确空间数据能回答什么问题。
2. 如果准备走 Bioconductor 路线，再读 OSTA。
3. 按任务读方法论文：空间变异基因、反卷积、空间域、邻域、通讯或整合。
4. 需要宣称某方法更优时，先看 benchmark，而不是只看原论文。
