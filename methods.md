# R Method Catalog
# R 方法目录

Use this file as a decision map. Each section gives common R choices, when to use them, and a paper or documentation link when available.

本文件按分析决策组织。每一节列出常用 R 方法、适用场景，以及可用论文或文档链接。

## 1. Data Containers and General Toolkits / 数据对象与通用工具

| Method | Use | 中文说明 | Link |
|---|---|---|---|
| `SpatialExperiment` | Bioconductor container for counts, coordinates, and images. | Bioconductor 空转基础对象。 | https://bioconductor.org/packages/SpatialExperiment/ |
| `SpatialFeatureExperiment` | Feature-level spatial geometry and spatial operations. | 支持更复杂空间几何和 feature 层级操作。 | https://bioconductor.org/packages/SpatialFeatureExperiment/ |
| `Seurat` spatial workflows | Familiar R workflow for Visium and image-based spatial data. | 常用且上手快，适合 Visium 和部分成像平台。 | https://satijalab.org/seurat/articles/spatial_vignette.html |
| `Giotto` | End-to-end spatial expression analysis and visualization. | 通用空间表达分析套件，图和空间统计功能完整。 | https://github.com/drieslab/Giotto |
| `Voyager` | Exploratory spatial analysis for `SpatialFeatureExperiment`. | 面向 Bioconductor 对象的空间探索和可视化。 | https://pachterlab.github.io/voyager/ |
| `semla` | Seurat-compatible spatial plotting and analysis helpers. | 与 Seurat 搭配的空间分析和绘图工具。 | https://ludvigla.github.io/semla/ |
| `SPATA2` | Spatial transcriptomics toolkit with visualization and annotation utilities. | 空间数据可视化、注释和探索工具。 | https://themilolab.github.io/SPATA2/ |
| `SpaceSequest` | Unified R pipeline for Visium, Visium HD, Xenium, GeoMx, and CosMx. | 多平台 R 流程集合。 | https://github.com/interactivereport/SpaceSequest |

## 2. QC and Normalization / 质控与标准化

| Method | Use | 中文说明 | Link |
|---|---|---|---|
| `SpaceTrooper` | Spatial transcriptomics QC. | 空转质控流程。 | https://github.com/drighelli/SpaceTrooper |
| `SpotSweeper` | Spatially aware spot QC. | 考虑空间邻域的 spot 质控。 | https://github.com/MicTott/SpotSweeper |
| `SpatialQM` | QC metrics for imaging-based ST such as Xenium, CosMx, and MERSCOPE. | 面向成像型空转的标准化质控指标。 | https://github.com/Center-for-Spatial-OMICs/SpatialQM |
| `SpaNorm` | Spatially aware normalization. | 同时考虑空间结构和测序深度的标准化。 | https://bioconductor.org/packages/SpaNorm/ |
| `Statial` | Spillover and local spatial effect analysis. | 用于空间邻近、溢出和局部效应分析。 | https://sydneybiox.github.io/Statial/ |
| `DenoIST` | Denoising for image-based spatial transcriptomics. | 成像型空转去噪。 | https://github.com/aaronkwc/DenoIST |
| `cellAdmix` | Evaluate and correct cell admixture in imaging-based data. | 评估和校正细胞混杂。 | https://github.com/kharchenkolab/cellAdmix |

## 3. Spatially Variable Genes and Spatial Patterns / 空间变异基因与空间模式

| Method | Use | 中文说明 | Link |
|---|---|---|---|
| `SPARK` | Spatial expression pattern detection with spatial generalized linear mixed models. | 用空间广义线性混合模型找空间表达模式。 | https://github.com/xzhoulab/SPARK |
| `SPARK-X` | Scalable non-parametric SVG detection. | 大数据上更可扩展的空间变异基因检测。 | https://github.com/xzhoulab/SPARK |
| `nnSVG` | Nearest-neighbor Gaussian process approach for SVGs. | 用近邻高斯过程找空间变异基因。 | https://github.com/lmweber/nnSVG |
| `trendsceek` | Spatial trend testing for transcriptomics. | 早期空间表达趋势检测方法。 | https://github.com/edsgard/trendsceek |
| `MERINGUE` | Spatial autocorrelation and co-expression analysis. | 空间自相关和共表达分析。 | https://github.com/JEFworks-Lab/MERINGUE |
| `SpaGene` | Pattern and colocalization detection. | 空间模式和共定位检测。 | https://github.com/liuqivandy/SpaGene |

## 4. Cell-Type Annotation and Deconvolution / 细胞类型注释与反卷积

| Method | Use | 中文说明 | Link |
|---|---|---|---|
| `spacexr` / `RCTD` | Robust cell-type decomposition of spots using scRNA-seq references. | 用单细胞参考稳健分解 spot 细胞组成。 | https://github.com/dmcable/spacexr |
| `C-SIDE` | Cell type-specific differential expression after RCTD. | RCTD 后做细胞类型特异空间差异表达。 | https://github.com/dmcable/spacexr |
| `CARD` | Spatially informed cell-type deconvolution. | 利用邻近 spot 组成相关性的反卷积。 | https://github.com/YingMa0107/CARD |
| `SPOTlight` | Seeded NMF regression for deconvolution. | 基于 seeded NMF 的 spot 反卷积。 | https://github.com/MarcElosua/SPOTlight |
| `STdeconvolve` | Reference-free topic-model deconvolution. | 无单细胞参考的 topic-model 反卷积。 | https://github.com/JEFworks-Lab/STdeconvolve |
| `SpatialDWLS` | Deconvolution implemented in Giotto. | Giotto 中的加权最小二乘反卷积。 | https://github.com/drieslab/Giotto |
| `InSituType` | Cell typing for CosMx data. | CosMx SMI 细胞类型注释。 | https://github.com/Nanostring-Biostats/InSituType |
| `ABCT` | Anchor-based cell typing. | 基于 anchor 的细胞类型识别。 | https://github.com/ercsb-sp/ABCT |

## 5. Tissue Domains, Niches, and Clustering / 空间域、生态位与聚类

| Method | Use | 中文说明 | Link |
|---|---|---|---|
| `BayesSpace` | Bayesian clustering and subspot resolution for Visium-like data. | Visium 空间域和亚 spot 分辨率增强。 | https://github.com/edward130603/BayesSpace |
| `BASS` | Multi-scale and multi-sample spatial clustering. | 多尺度、多样本空间聚类。 | https://github.com/zhengli09/BASS |
| `BANKSY` | Unified cell typing and tissue domain segmentation. | 同时考虑自身表达和微环境表达的细胞/空间域识别。 | https://github.com/prabhakarlab/Banksy |
| `smoothclust` | Spatial clustering with smoothness. | 带空间平滑约束的聚类。 | https://github.com/lmweber/smoothclust |
| `SpaTopic` | Spatial topic modeling. | 空间 topic 建模，用于主题和空间域。 | https://github.com/compbioNJU/SpaTopic |
| `hdWGCNA` spatial workflow | Spatial co-expression modules. | 空转加权共表达网络模块分析。 | https://smorabit.github.io/hdWGCNA/articles/ST_basics.html |
| `Vesalius` | Multi-scale mapping of cell states across samples. | 多尺度、多上下文细胞状态映射。 | https://github.com/WonLab-CS/Vesalius |
| `SuperSpot` | Metacell-style summarization for spatial data. | 空间数据的 metacell / super-spot 汇总。 | https://github.com/GfellerLab/SuperSpot |
| `SEraster` | Rasterization for scalable spatial analysis. | 栅格化空间数据以提升可扩展性。 | https://github.com/JEFworks-Lab/SEraster |

## 6. Neighborhoods, Colocalization, and Cell-Cell Communication / 邻域、共定位与细胞通讯

| Method | Use | 中文说明 | Link |
|---|---|---|---|
| `spicyR` | Spatial association and cell-type interaction testing. | 细胞类型空间关联和互作检验。 | https://sydneybiox.github.io/spicyR/ |
| `HoodscanR` | Neighborhood analysis. | 细胞邻域扫描和统计。 | https://github.com/DavisLaboratory/hoodscanR |
| `CRAWDAD` | Directional adjacency distributions. | 方向性邻接关系分析。 | https://github.com/JEFworks-Lab/CRAWDAD |
| `mistyR` | Multi-view explanation of local and broader spatial effects. | 多视角解释局部和远端空间影响。 | https://github.com/saezlab/mistyR |
| `CellChat` | Ligand-receptor communication inference with spatial support. | 空间数据中的配体-受体通讯推断。 | https://github.com/jinworks/CellChat |
| `SpaTalk` | Spatial cell-cell communication with knowledge graph support. | 利用空间和知识图谱约束通讯推断。 | https://github.com/ZJUFanLab/SpaTalk |
| `NicheNet` | Link ligands to downstream target genes. | 连接配体和下游靶基因响应。 | https://github.com/saeyslab/nichenetr |
| `CatsCradle` | Tissue neighborhood analysis. | 组织邻域框架。 | https://github.com/AnnaLaddach/CatsCradle |

## 7. Differential Expression and Perturbation / 差异表达与扰动分析

| Method | Use | 中文说明 | Link |
|---|---|---|---|
| `C-SIDE` | Spatial or condition-aware cell type-specific DE. | 细胞类型特异的空间/条件差异表达。 | https://github.com/dmcable/spacexr |
| `spatialGE` | Spatial gene expression analysis and DE. | 空间表达和差异分析。 | https://github.com/FridleyLab/spatialGE |
| `Niche-DE` | Context-dependent niche differential expression. | niche 依赖的空间差异表达。 | https://github.com/kaishumason/NicheDE |
| `smiDE` | Spatial differential expression for imaging-based ST. | 成像型空间差异表达。 | https://github.com/Nanostring-Biostats/CosMx-Analysis-Scratch-Space/tree/Main/_code/smiDE |
| `Vespucci` | Spatial perturbation region prioritization. | 扰动响应空间区域优先级分析。 | https://github.com/neurorestore/Vespucci |

## 8. Multi-Sample Integration and Alignment / 多样本整合与配准

| Method | Use | 中文说明 | Link |
|---|---|---|---|
| `PRECAST` | Embedding, clustering, and alignment across ST samples. | 多样本空间表达嵌入、聚类和配准。 | https://github.com/feiyoung/PRECAST |
| `SPIRAL` | Integration and alignment across conditions or technologies. | 跨实验、条件和技术平台的整合配准。 | https://github.com/guott15/SPIRAL |
| `BASS` | Multi-sample shared domain analysis. | 多样本共享空间域分析。 | https://github.com/zhengli09/BASS |
| `SpatialMNN` | Shared niche identification between slides. | 不同切片间共享 niche 识别。 | https://github.com/Pixel-Dream/spatialMNN |
| `SpaMTP` | Spatial multi-task prediction and alignment. | 空间多任务预测和配准。 | https://github.com/GenomicsMachineLearning/SpaMTP |

## 9. Visualization and Reporting / 可视化与报告

| Method | Use | 中文说明 | Link |
|---|---|---|---|
| `Voyager` | Spatial maps, autocorrelation, and exploratory plots. | 空间图、自相关和探索性可视化。 | https://pachterlab.github.io/voyager/ |
| `semla` | Publication-oriented spatial plots around Seurat objects. | 基于 Seurat 对象的高质量空间图。 | https://ludvigla.github.io/semla/ |
| `SPATA2` | Interactive spatial visualization and analysis. | 交互式空间可视化和分析。 | https://themilolab.github.io/SPATA2/ |
| `Giotto Viewer` | Interactive viewing from Giotto workflows. | Giotto 流程的交互式查看。 | https://giottosuite.readthedocs.io/ |

## Notes / 注意

- Always check that spatial coordinates are numeric and aligned with image scale before spatial operations.
- For deconvolution, do not over-trust imputed expression; benchmark papers often evaluate deconvolution on raw or carefully normalized data.
- For imaging-based data, segmentation, transcript assignment, and cell-size normalization can dominate downstream biology.

- 做任何空间操作前，先确认坐标为数值型，并且与图像比例一致。
- 反卷积时不要盲目信任补全表达矩阵；多数 benchmark 更强调原始或谨慎标准化后的数据。
- 成像型空转中，分割、转录本归属和细胞大小标准化常常决定后续结论质量。
