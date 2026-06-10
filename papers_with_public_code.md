# R Papers with Public Code
# 带公开代码的 R 空间转录组学习文章

This page is a learning-oriented reading list. It focuses on papers, protocols, benchmarks, and tutorial-style resources that are useful for learning the R methods listed in this repository and that provide public code, package source, analysis scripts, or executable vignettes.

本页是面向学习的阅读清单。收录重点不是“所有论文”，而是能帮助学习本仓库 R 方法、并且带公开代码、包源码、分析脚本或可运行 vignette 的文章、协议、benchmark 和教程型资源。

## Table of Contents / 目录

- [How to Use This List / 如何使用](#how-to-use)
- [Core R Workflow Papers / R 核心流程文章](#core-workflow)
- [Task-Oriented Papers with Code / 按任务整理的文章与代码](#task-oriented)
- [Suggested Learning Order / 建议学习顺序](#learning-order)
- [Selection Rules / 收录规则](#selection-rules)

<a id="how-to-use"></a>

## How to Use This List / 如何使用

- Read the **paper** for the biological or statistical idea.
- Open the **code** link and run the smallest tutorial first.
- Map each paper to a workflow stage: QC, SVG, deconvolution, domain detection, communication, integration, or reporting.
- Keep notes on input format: `Seurat`, `SpatialExperiment`, `SpatialFeatureExperiment`, `Giotto`, raw count matrix, or coordinates.

- 先读 **Paper** 理解生物学问题或统计思想。
- 再打开 **Code** 链接，优先跑最小 tutorial 或 vignette。
- 把每篇文章归到一个流程节点：质控、空间变异基因、反卷积、空间域、通讯、整合或报告。
- 学习时记录输入格式：`Seurat`、`SpatialExperiment`、`SpatialFeatureExperiment`、`Giotto`、原始 count matrix 或坐标。

<a id="core-workflow"></a>

## Core R Workflow Papers / R 核心流程文章

| Stage | Paper / Resource | Methods | Public code / tutorial | Why learn it / 学习价值 |
|---|---|---|---|---|
| End-to-end workflow | [Giotto, a toolbox for integrative analysis and visualization of spatial expression data](https://doi.org/10.1186/s13059-021-02286-2) | Giotto | [drieslab/Giotto](https://github.com/drieslab/Giotto), [Giotto docs](https://giottosuite.readthedocs.io/) | Learn an end-to-end R spatial workflow covering preprocessing, visualization, spatial genes, enrichment, and interaction. / 学习完整 R 空转流程。 |
| Protocol | [Analyzing Spatial Transcriptomics Data Using Giotto](https://pmc.ncbi.nlm.nih.gov/articles/PMC9009248/) | Giotto | [Giotto site](https://rubd.github.io/Giotto_site/), [giotto_workshop_2024](https://github.com/drieslab/giotto_workshop_2024) | Protocol-style paper; useful for following steps rather than only reading method theory. / 协议型文章，适合跟着步骤练。 |
| Bioconductor workflow | [Orchestrating Spatially-Resolved Transcriptomics Analysis with Bioconductor](https://lmweber.org/OSTA/) | SpatialExperiment, SpatialFeatureExperiment, Voyager, nnSVG | [OSTA book](https://lmweber.org/OSTA/) | Best entry point for Bioconductor object thinking and reproducible R notebooks. / 学 Bioconductor 对象体系的入口。 |
| Seurat tutorial | [Analysis, visualization, and integration of spatial datasets with Seurat](https://satijalab.org/seurat/articles/spatial_vignette.html) | Seurat | [Seurat spatial vignette](https://satijalab.org/seurat/articles/spatial_vignette.html) | Practical baseline for Visium-style data and label transfer. / Visium 入门和标签转移基线。 |

<a id="task-oriented"></a>

## Task-Oriented Papers with Code / 按任务整理的文章与代码

| Task | Paper | Methods | Public code / tutorial | What to learn / 学什么 |
|---|---|---|---|---|
| Spatially variable genes | [Statistical analysis of spatial expression patterns for spatially resolved transcriptomic studies](https://doi.org/10.1038/s41592-019-0701-7) | SPARK | [xzhoulab/SPARK](https://github.com/xzhoulab/SPARK), [SPARK docs](https://xzhoulab.github.io/SPARK/01_about/) | Count-based spatial pattern testing and calibrated p-values. / 基于 count 的空间表达模式检验。 |
| Spatially variable genes | [SPARK-X: non-parametric modeling enables scalable and robust detection of spatial expression patterns](https://doi.org/10.1186/s13059-021-02404-0) | SPARK-X | [xzhoulab/SPARK](https://github.com/xzhoulab/SPARK), [Xiang Zhou software page](https://xiangzhou.github.io/software/) | Scalable SVG testing for larger spatial datasets. / 大规模空间数据 SVG 检测。 |
| Spatially variable genes | [nnSVG for the scalable identification of spatially variable genes using nearest-neighbor Gaussian processes](https://doi.org/10.1038/s41467-023-39748-z) | nnSVG | [lmweber/nnSVG](https://github.com/lmweber/nnSVG), [lmweber/nnSVG-analyses](https://github.com/lmweber/nnSVG-analyses) | How Gaussian-process SVG models are made scalable. / 学近邻高斯过程如何扩展到空转。 |
| Deconvolution | [Robust decomposition of cell type mixtures in spatial transcriptomics](https://doi.org/10.1038/s41587-021-00830-w) | RCTD / spacexr | [dmcable/spacexr](https://github.com/dmcable/spacexr), [SCP948 data and code note](https://singlecell.broadinstitute.org/single_cell/study/SCP948/robust-decomposition-of-cell-type-mixtures-in-spatial-transcriptomics) | Reference-based deconvolution and doublet handling. / 学参考型反卷积和 doublet 处理。 |
| Cell-type-specific DE | [A statistical method to uncover cell type-specific gene expression changes in spatial transcriptomics](https://doi.org/10.1038/s41592-022-01576-2) | C-SIDE / spacexr | [dmcable/spacexr](https://github.com/dmcable/spacexr) | DE after deconvolution, including spatial or condition effects. / 反卷积后的细胞类型特异差异表达。 |
| Deconvolution | [Spatially informed cell-type deconvolution for spatial transcriptomics](https://doi.org/10.1038/s41587-022-01273-7) | CARD | [YingMa0107/CARD](https://github.com/YingMa0107/CARD), [Xiang Zhou CARD page](https://xiangzhou.github.io/software/) | Spatial smoothing of cell-type proportions across nearby locations. / 学如何利用邻近 spot 组成相关性。 |
| Deconvolution | [SPOTlight: seeded NMF regression to deconvolute spatial transcriptomics spots](https://doi.org/10.1093/nar/gkab043) | SPOTlight | [MarcElosua/SPOTlight](https://github.com/MarcElosua/SPOTlight), [SPOTlight paper analysis](https://github.com/MarcElosua/SPOTlight_deconvolution_analysis), [kidney vignette](https://marcelosua.github.io/SPOTlight/articles/SPOTlight_kidney.html) | NMF-based marker/topic workflow for spot mixtures. / 学 seeded NMF 反卷积。 |
| Reference-free deconvolution | [Reference-free cell type deconvolution of multi-cellular pixel-resolution spatial transcriptomics data](https://doi.org/10.1038/s41467-022-30033-z) | STdeconvolve | [JEFworks-Lab/STdeconvolve](https://github.com/JEFworks-Lab/STdeconvolve), [STdeconvolve site](https://jef.works/STdeconvolve/) | Deconvolution without scRNA-seq reference. / 学无单细胞参考的反卷积。 |
| Spatial domains | [Spatial transcriptomics at subspot resolution with BayesSpace](https://doi.org/10.1038/s41587-021-00935-2) | BayesSpace | [edward130603/BayesSpace](https://github.com/edward130603/BayesSpace), [Bioconductor package](https://bioconductor.org/packages/BayesSpace/) | Bayesian clustering and subspot resolution enhancement. / 学空间先验聚类和亚 spot 增强。 |
| Multi-sample domains | [BASS: multi-scale and multi-sample analysis enables accurate cell type clustering and spatial domain detection](https://doi.org/10.1186/s13059-022-02734-7) | BASS | [zhengli09/BASS](https://github.com/zhengli09/BASS), [BASS analysis site](https://zhengli09.github.io/BASS-Analysis/) | Joint cell clustering and tissue-domain detection across samples. / 学多样本、多尺度空间域分析。 |
| Integration | [Probabilistic embedding, clustering, and alignment for integrating spatial transcriptomics data with PRECAST](https://doi.org/10.1038/s41467-023-35947-w) | PRECAST | [feiyoung/PRECAST](https://github.com/feiyoung/PRECAST), [PRECAST_Analysis](https://github.com/feiyoung/PRECAST_Analysis), [PRECAST vignettes](https://feiyoung.github.io/PRECAST/articles/PRECAST.Simu.html) | Multi-slice embedding, clustering, and batch-aware alignment. / 学多切片整合和空间聚类。 |
| Domains and niches | [BANKSY unifies cell typing and tissue domain segmentation for scalable spatial omics data analysis](https://doi.org/10.1038/s41588-024-01664-3) | BANKSY | [prabhakarlab/Banksy](https://github.com/prabhakarlab/Banksy), [BANKSY docs](https://prabhakarlab.github.io/Banksy/) | How neighborhood-augmented features improve cell typing and domain detection. / 学邻域增强特征。 |
| Neighborhood modeling | [MISTy: Explainable multiview framework for dissecting spatial relationships from highly multiplexed data](https://doi.org/10.1186/s13059-022-02663-5) | mistyR | [saezlab/mistyR](https://github.com/saezlab/mistyR) | Multiview local and broader tissue-context effects. / 学局部和远端空间影响建模。 |
| Communication | [Inference and analysis of cell-cell communication using CellChat](https://doi.org/10.1038/s41467-021-21246-9) | CellChat | [jinworks/CellChat](https://github.com/jinworks/CellChat), [spatial CellChat tutorial](https://github.com/jinworks/CellChat/blob/main/tutorial/CellChat_analysis_of_spatial_transcriptomics_data.Rmd) | Ligand-receptor communication with spatial constraints and visualization. / 学空间通讯推断和可视化。 |
| Communication | [Spatially resolved transcriptomics deconvolutes ligand-receptor-mediated cell-cell communication](https://github.com/ZJUFanLab/SpaTalk) | SpaTalk | [ZJUFanLab/SpaTalk](https://github.com/ZJUFanLab/SpaTalk) | Communication inference linked to spatial deconvolution and knowledge graphs. / 学通讯推断和知识图谱约束。 |
| Benchmark | [Benchmarking clustering, alignment, and integration methods for spatial transcriptomics](https://doi.org/10.1186/s13059-024-03361-0) | Multiple R/Python tools | [maiziezhoulab/BenchmarkST](https://github.com/maiziezhoulab/BenchmarkST), [BenchmarkST docs](https://benchmarkst-reproducibility.readthedocs.io/) | Read before choosing clustering or integration methods for real projects. / 选空间聚类和整合方法前先读。 |
| Benchmark | [A comprehensive benchmarking with practical guidelines for cellular deconvolution of spatial transcriptomics](https://doi.org/10.1038/s41467-023-37168-7) | RCTD, CARD, SPOTlight, SpatialDWLS, cell2location | [paper](https://doi.org/10.1038/s41467-023-37168-7) | Practical method-selection guidance for deconvolution. / 反卷积选型指南。 |

<a id="learning-order"></a>

## Suggested Learning Order / 建议学习顺序

1. Start with Seurat spatial vignette or OSTA to understand object structure.
2. Run one full Giotto or Seurat workflow on a public Visium dataset.
3. Learn SVG methods with SPARK-X or nnSVG.
4. Learn deconvolution with RCTD first, then compare CARD and SPOTlight.
5. Learn spatial domains with BayesSpace or BANKSY.
6. Add communication analysis with CellChat after you have credible cell-type labels.
7. Read benchmark papers when choosing methods for a real project.

1. 先看 Seurat spatial vignette 或 OSTA，理解对象结构。
2. 用公开 Visium 数据跑一遍 Giotto 或 Seurat 全流程。
3. 用 SPARK-X 或 nnSVG 学空间变异基因。
4. 先学 RCTD，再比较 CARD 和 SPOTlight。
5. 用 BayesSpace 或 BANKSY 学空间域。
6. 有可信细胞类型标签后，再做 CellChat 通讯分析。
7. 真正做项目选型前，再读 benchmark。

<a id="selection-rules"></a>

## Selection Rules / 收录规则

- The paper/resource must connect to at least one R method in this repository.
- Public code can be a package source repository, paper reproduction repository, vignette, protocol, or executable tutorial.
- Benchmark papers are included when they help decide which method to learn or use.
- This list is curated for learning value, not citation count.

- 文章或资源必须对应本仓库至少一个 R 方法。
- 公开代码可以是包源码、论文复现仓库、vignette、protocol 或可运行教程。
- benchmark 如果能帮助方法选型，也收录。
- 本清单按学习价值整理，不按引用量排序。
