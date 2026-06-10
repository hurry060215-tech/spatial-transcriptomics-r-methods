# Spatial Transcriptomics R Methods
# 空间转录组 R 方法目录

This repository is a curated R-only map for spatial transcriptomics analysis. It follows the usual analysis logic rather than a pure alphabetical list: data model, QC, normalization, spatial statistics, cell-type inference, domains, neighborhoods, communication, integration, and reporting.

本仓库是一个只收录 R / Bioconductor / R Shiny 方法的空间转录组方法目录。编排方式按常见分析流程展开，而不是简单按字母排序：数据对象、质控、标准化、空间统计、细胞类型推断、空间域、邻域、通讯、整合和可视化汇报。

## Table of Contents / 目录

- [Scope / 收录范围](#scope)
- [Recommended Workflow / 推荐分析路线](#recommended-workflow)
- [Practical Routes / 实用组合](#practical-routes)
- [R Method Catalog / R 方法目录](methods.md)
  - [Data containers and general toolkits](methods.md#data-containers)
  - [QC and normalization](methods.md#qc-normalization)
  - [Spatially variable genes and patterns](methods.md#spatial-signal)
  - [Cell-type annotation and deconvolution](methods.md#cell-types)
  - [Tissue domains and niches](methods.md#domains-niches)
  - [Neighborhoods and communication](methods.md#neighborhoods-communication)
  - [Integration and alignment](methods.md#integration-alignment)
- [Papers / 论文](papers.md)
- [Papers with public code / 带公开代码的学习文章](papers_with_public_code.md)

<a id="scope"></a>

## Scope / 收录范围

- Include: methods with a usable R package, Bioconductor package, or R-first workflow.
- Exclude: Python-only, Julia-only, JavaScript-only, GUI-only tools unless they are part of an R workflow.
- Prefer: tools with papers, maintained documentation, or clear examples on public spatial datasets.

- 收录：有可用 R 包、Bioconductor 包或以 R 为主的流程。
- 不收录：纯 Python、Julia、JavaScript、纯 GUI 工具，除非它们明确嵌入 R 流程。
- 优先：有论文、文档、示例数据或可复现教程的方法。

<a id="recommended-workflow"></a>

## Recommended Workflow / 推荐分析路线

| Stage | English goal | 中文目标 | Representative R choices |
|---|---|---|---|
| 1. Data model | Put counts, coordinates, images, and metadata into stable containers. | 把表达矩阵、坐标、图像和元数据放入稳定对象。 | `SpatialExperiment`, `SpatialFeatureExperiment`, `Seurat`, `Giotto` |
| 2. QC | Remove low-quality spots/cells, artifacts, and suspicious regions. | 去除低质量 spot/细胞、伪影和异常区域。 | `SpaceTrooper`, `SpotSweeper`, `SpatialQM`, `semla` |
| 3. Normalization | Correct library-size, probe, cell-size, and platform effects. | 校正测序深度、探针、细胞大小和平台偏差。 | `Seurat`, `SpaNorm`, `SpatialExperiment` workflows |
| 4. Basic structure | PCA/UMAP, clustering, marker genes, spatial plots. | 降维、聚类、marker 和空间可视化。 | `Seurat`, `Giotto`, `Voyager`, `SPATA2` |
| 5. Spatial signal | Find spatially variable genes and spatial gradients. | 寻找空间变异基因和空间梯度。 | `SPARK`, `SPARK-X`, `nnSVG`, `trendsceek`, `MERINGUE` |
| 6. Cell types | Transfer labels or deconvolve spot mixtures with scRNA-seq references. | 用单细胞参考做标签转移或 spot 细胞类型分解。 | `spacexr/RCTD`, `CARD`, `SPOTlight`, `STdeconvolve`, `SpatialDWLS` |
| 7. Domains and niches | Segment tissue domains, neighborhoods, and microenvironments. | 识别组织空间域、邻域和微环境。 | `BayesSpace`, `BASS`, `BANKSY`, `smoothclust`, `SpaTopic` |
| 8. Neighborhood statistics | Test colocalization, enrichment, distances, and local interactions. | 检验共定位、富集、距离和局部相互作用。 | `spicyR`, `Statial`, `mistyR`, `HoodscanR`, `CRAWDAD` |
| 9. Cell-cell communication | Add spatial constraints to ligand-receptor hypotheses. | 在配体-受体推断中加入空间约束。 | `CellChat`, `SpaTalk`, `NicheNet`, `mistyR` |
| 10. Integration | Align slices, batches, platforms, or samples. | 整合切片、批次、平台或多样本。 | `PRECAST`, `SPIRAL`, `BASS`, `SpatialMNN`, `SpaMTP` |
| 11. Reporting | Produce interpretable figures and reproducible reports. | 输出可解释图片和可复现报告。 | `Voyager`, `semla`, `SPATA2`, `ggplot2`, `patchwork` |

<a id="practical-routes"></a>

## Practical Routes / 实用组合

**10x Visium / spot-based data**

Use `Seurat` or `SpatialExperiment` for import and baseline QC, `SPARK-X` or `nnSVG` for spatially variable genes, `RCTD` or `CARD` for deconvolution, and `BayesSpace` or `BANKSY` for domains.

**10x Visium / spot 数据**

可用 `Seurat` 或 `SpatialExperiment` 读入和做基础质控，用 `SPARK-X` 或 `nnSVG` 找空间变异基因，用 `RCTD` 或 `CARD` 做反卷积，用 `BayesSpace` 或 `BANKSY` 做空间域。

**Xenium / CosMx / MERFISH cell-level data**

Use `SpatialFeatureExperiment` or `Giotto` for data containers, `SpatialQM` or `semla` for QC, `BANKSY` or `smoothclust` for domains, and `spicyR`, `Statial`, or `mistyR` for neighborhood biology.

**Xenium / CosMx / MERFISH 细胞级数据**

建议用 `SpatialFeatureExperiment` 或 `Giotto` 组织对象，用 `SpatialQM` 或 `semla` 做质控，用 `BANKSY` 或 `smoothclust` 分空间域，用 `spicyR`、`Statial` 或 `mistyR` 分析邻域生物学。

**Multi-slice or cohort analysis**

Start with per-sample QC before integration. Use `PRECAST`, `BASS`, `SPIRAL`, or `SpatialMNN` depending on whether the target is shared domains, slice alignment, or cross-sample niche comparison.

**多切片或队列分析**

先做单样本质控，再整合。若重点是共享空间域、多切片配准或跨样本 niche 对比，可分别考虑 `PRECAST`、`BASS`、`SPIRAL` 或 `SpatialMNN`。

## Files / 文件

- [methods.md](methods.md): R methods arranged by analysis step.
- [papers.md](papers.md): reviews, benchmarks, and representative method papers.
- [papers_with_public_code.md](papers_with_public_code.md): learning-oriented papers, protocols, benchmarks, and tutorials with public code.
- [CONTRIBUTING.md](CONTRIBUTING.md): lightweight rules for adding new methods.

- [methods.md](methods.md)：按分析步骤整理的 R 方法清单。
- [papers.md](papers.md)：综述、benchmark 和代表性方法论文。
- [papers_with_public_code.md](papers_with_public_code.md)：带公开代码、适合跟着学习的文章、协议、benchmark 和教程。
- [CONTRIBUTING.md](CONTRIBUTING.md)：新增方法的简单规范。

## Source Inspiration / 参考来源

This repository is inspired by public spatial omics lists, especially:

- [crazyhottommy/awesome_spatial_omics](https://github.com/crazyhottommy/awesome_spatial_omics)
- [p-gueguen/Spatial_transcriptomics_tools](https://github.com/p-gueguen/Spatial_transcriptomics_tools)

The entries here are reorganized by R-only usability and by a practical analysis path.
