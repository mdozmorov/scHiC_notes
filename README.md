# Notes on single-cell Hi-C technologies, tools, and data

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT) [![PR's Welcome](https://img.shields.io/badge/PRs-welcome-brightgreen.svg?style=flat)](http://makeapullrequest.com)

Single-cell 3D genomics notes. Please, [contribute and get in touch](CONTRIBUTING.md)! See [MDmisc notes](https://github.com/mdozmorov/MDmisc_notes) for other programming and genomics-related notes.

# Table of content

<!-- START doctoc generated TOC please keep comment here to allow auto update -->
<!-- DON'T EDIT THIS SECTION, INSTEAD RE-RUN doctoc TO UPDATE -->


- [Tools](#tools)
  - [Normalization](#normalization)
  - [Clustering](#clustering)
  - [Compartment detection](#compartment-detection)
  - [Loop detection](#loop-detection)
  - [TAD detection](#tad-detection)
  - [3D modeling](#3d-modeling)
  - [Simulation](#simulation)
- [Papers](#papers)
  - [Clustering, embedding](#clustering-embedding)
  - [Technologies, data](#technologies-data)
    - [scHi-C multi-omics](#schi-c-multi-omics)
    - [Imaging](#imaging)

<!-- END doctoc generated TOC please keep comment here to allow auto update -->

## Tools

- <a name="schicexplorer">[scHiCExplorer](https://github.com/joachimwolff/scHiCExplorer)</a> - Single-cell Hi-C data analysis toolbox, Python, from processing to normalization, clustering, compartment identification, visualization. <details>
    <summary>Paper</summary>
    Wolff, Joachim, Rolf Backofen, and Björn Grüning. “Robust and Efficient Single-Cell Hi-C Clustering with Approximate k-Nearest Neighbor Graphs.” Bioinformatics 37, no. 22 (2021): 4006–13. https://doi.org/10.1093/bioinformatics/btab394.

    Wolff, Joachim, Nezar Abdennur, Rolf Backofen, and Björn Grüning. “Scool: A New Data Storage Format for Single-Cell Hi-C Data.” Bioinformatics 37, no. 14 (2021): 2053–54. https://doi.org/10.1093/bioinformatics/btaa924.

    Wolff, Joachim, Leily Rabbani, Ralf Gilsbach, et al. “Galaxy HiCExplorer 3: A Web Server for Reproducible Hi-C, Capture Hi-C and Single-Cell Hi-C Data Analysis, Quality Control and Visualization.” Nucleic Acids Research 48, no. W1 (2020): W177–84. https://doi.org/10.1093/nar/gkaa220.
</details>

- <a name="dip-c">[tanlongzhi/dip-c](https://github.com/tanlongzhi/dip-c)</a> - Tools to analyze Dip-C (or other 3C/Hi-C) data. See [Tan et al. 2018](#dipc)

- <a name="nuc_processing">[nuc_processing](https://github.com/tjs23/nuc_processing)</a> - Chromatin contact paired-read single-cell Hi-C processing module for Nuc3D and NucTools. See [Stevens et al. 2017](#stevens2017)

- <a name="hickit">[lh3/hickit](https://github.com/lh3/hickit)</a> - TAD calling, phase imputation, 3D modeling and more for diploid single-cell Hi-C (Dip-C) and general Hi-C. See [Tan et al. 2018](#dipc)

### Normalization

- <a name="bandnorm">[BandNorm](https://github.com/keleslab/BandNorm)</a> and <a name="scvi-3d">[scVI-3D](https://github.com/keleslab/scVI-3D)</a> (formerly 3DVI) methods for normalizing and denoising single-cell Hi-C data. BandNorm - an R package, distance-centric band normalization approach, improves cell clustering. scVI-3D - deep generative modeling framework using Poisson and Negative Binomial distributions to model scHi-C counts, accounting for library size and batch effect for each band matrix, learns a low-dimensional representation of scHi-C data, denoises and enables 3D compartment identification (uses scvi-tools). Compared against library size scaling methods (global CellScale and local BandScale), and [scHiCluster](#schicluster), [scHiC Topics](#schic-topics), [Higashi](#higashi) (Table 1 - overview of 8 methods total). Evaluated clustering ARI/silhouette on Ramani2017, Kim2020, Lee2019, and Li2019 scHi-C datasets, 1Mb resolution (Supplementary Table 1). Differential TAD boundaries detection evaluated on TADcompare, diffHiC, CHESS using concordance with bulk data. [Tweet](https://twitter.com/yezhengSTAT/status/1370226715293708290?s=20) <details>
    <summary>Paper</summary>
    Zheng, Ye, Siqi Shen, and Sündüz Keleş. “Normalization and De-Noising of Single-Cell Hi-C Data with BandNorm and scVI-3D.” Genome Biology 23, no. 1 (2022): 222. https://doi.org/10.1186/s13059-022-02774-z.
</details>

- <a name="schicnorm">[scHiCNorm](https://github.com/zwang-bioinformatics/scHiCNorm)</a> - scHi-C normalization using regression against known biases (cutting site density, mappability, CG) using six distributions. Filter out cells with less than 50,000 uniquely mapped reads, merge cells, 1Mb resolution. Ramani 2017 data, 74 matrices. Correlations are assumed to be driven by biases, and a decrease in between-dataset correlation and an increase in variability are judged as good. <details>
    <summary>Paper</summary>
    Liu, Tong, and Zheng Wang. “scHiCNorm: A Software Package to Eliminate Systematic Biases in Single-Cell Hi-C Data.” Bioinformatics 34, no. 6 (2018): 1046–47. https://doi.org/10.1093/bioinformatics/btx747.
</details>

### Clustering

- <a name="schiclassifier">[scHiClassifier](https://github.com/HaoWuLab-Bioinformatics/scHiClassifier)</a> - a deep learning architecture (multi-head transformer x2, 1D CNN x2, feature fusion module) for cell type prediction in scHi-C data. 1Mbp resolution. Four feature sets (smoothed bin contact probability (SBCP), neighbors bin contact probability (NBCP), smoothed small domain contact probability (SSDCP), and plus small domain contact probability (PSDCP)). Intro in cell clustering. Tested on 8 scHi-C datasets, benchmarked against existing annotations. Outperforms scHiCStackL, logistic regression, random forest, SVM, robust to data perturbations and dropout. [Github](https://github.com/HaoWuLab-Bioinformatics/scHiClassifier) has scripts to process individual datasets. <details>
    <summary>Paper</summary>
    Zhou, Xiangfei, and Hao Wu. “scHiClassifier: A Deep Learning Framework for Cell Type Prediction by Fusing Multiple Feature Sets from Single-Cell Hi-C Data.” Briefings in Bioinformatics 26, no. 1 (2024): bbaf009. https://doi.org/10.1093/bib/bbaf009.
</details>

- <a name="fast-higashi">[Fast-Higashi](https://github.com/ma-compbio/Fast-Higashi)</a> - scHi-C analysis for precise single-cell clustering (rare cell type identification), trajectory inference, differential contact analysis (meta-interactions). Models scHi-C data using tensor decomposition ([PARAFAC2](https://doi.org/10.1016/j.chemolab.2020.104127) joint factorization algorithm, decomposes chromosome-specific 3-way tensors into four factors, Figure 1, Methods). Partial random walk with restart to impute the data. Applied to three 500kb scHi-C datasets ([Tan et al. 2021](https://doi.org/10.1016/j.cell.2020.12.032), [Liu et al. 2021](https://doi.org/10.1038/s41586-020-03182-8), [Lee et al. 2019](https://doi.org/10.1038/s41592-019-0547-z), and more). Compared with [scVI-3D](#scvi-3d), [scHiCluster](#schicluster), [Higashi](#higashi) (modularity score, ARI, adjusted mutual information, F1 scores), improves detection of rare cell types, trajectories, cell type-specific connections, aggregated A/B compartment analysis. Fast. Can initialize Higashi for better performance. Python/Pytorch code on [Zenodo](https://zenodo.org/record/7023632). <details>
    <summary>Paper</summary>
    Zhang, Ruochi, Tianming Zhou, and Jian Ma. “Ultrafast and Interpretable Single-Cell 3D Genome Analysis with Fast-Higashi.” Cell Systems 13, no. 10 (2022): 798–807.e6. https://doi.org/10.1016/j.cels.2022.09.004.
</details>

- <a name="higashi">[Higashi](https://github.com/ma-compbio/Higashi)</a> - hypergraph representation learning for scHi-C embedding (learning node embedding of the hypergraph) and imputation (predicting missing hyperedges within the hypergraph). Whole scHi-C dataset as a hypergraph, with cell nodes and genomic bin nodes. Uses the [Hyper-SAGNN](#hyper-sagnn) architecture. Imputation by borrowing information from k-nearest neighbors in the embedding space. Detects TAD-like structures. Applied to 4D Nucleome, Ramani, Nagano scHi-C data. Outperforms HiCRep/MDS, [scHiCluster](#schicluster), and LDA in imputation and cell clustering. Can incorporate other omics modalities, and shows improved performance on single-nucleus methyl-3C ([sn-m3C-seq](#sn-m3c-seq)) scHi-C and methylation data in human prefrontal cortex cells. Robust to downsampling. A/B compartments detection improved after imputation. Improved detection of TAD-like structures using insulation scores, genes associated with variable boundaries. Methods and supplementary detail network structure, input as triplets of attributes of one cell node and two genomic bin nodes, loss function, training. <details>
    <summary>Paper</summary>
    Zhang, Ruochi, Tianming Zhou, and Jian Ma. “Multiscale and Integrative Single-Cell Hi-C Analysis with Higashi.” Nature Biotechnology 40, no. 2 (2022): 254–61. https://doi.org/10.1038/s41587-021-01034-y.
</details>

- <a name="schictools">[scHiCTools](https://github.com/liu-bioinfo-lab/scHiCTools)</a> - a set of tools for high-level analysis (clustering) of scHi-C data. Project single cells in a lower-dimensional Euclidean space. Three methods for smoothing scHi-C data (linear convolution, random walk, network enhancing), three projection methods (fastHiCRep, Selfish, newly developed InnerProduct), three embedding methods if assuming cells come from a continuous manifold (MDS, t-SNE, PHATE), or three clustering methods if assuming cells are from different clusters (k-means, spectral clustering, [scHiCluster](#schicluster)). Brief Methods of each approach. Tested on Nagano 2017 cell-cycle dataset. InnerProduct captures cell similarity well, any embedding works well, linear convolution and random walk improve projections at high dropout rates. QC plots. ACROC - area under the curve of a circular ROC calculation. Input - text matrices. Python 3. <details>
    <summary>Paper</summary>
    Li, Xinjun, Fan Feng, Hongxi Pu, Wai Yan Leung, and Jie Liu. “scHiCTools: A Computational Toolbox for Analyzing Single-Cell Hi-C Data.” PLOS Computational Biology 17, no. 5 (2021): e1008978. https://doi.org/10.1371/journal.pcbi.1008978.
</details>

- <a name="hyper-sagnn">[Hyper-SAGNN](https://github.com/ma-compbio/Hyper-SAGNN)</a> - self-attention based graph neural network applicable to homogeneous and heterogeneous hypergraphs. Applied to scHi-C Ramani and Nagano data. Compared with DeepWalk, LINE, and HEBE. Not compared with hyper2vec and node2vec. Outperforms HiCRep+MDS and [scHiCluster](#schicluster) in measuring scHi-C similarity. Demo of other applications. <details>
    <summary>Paper</summary>
    Zhang, Ruochi, Yuesong Zou, and Jian Ma. “Hyper-SAGNN: A Self-Attention Based Graph Neural Network for Hypergraphs.” Paper presented at the International Conference on Learning Representations (ICLR), 2020. https://doi.org/10.48550/arXiv.1911.02613.
</details>

- <a name="schicluster">[scHiCluster](https://github.com/zhoujt1994/scHiCluster)</a> - single-cell Hi-C clustering algorithm based on imputation using linear convolution (neighborhood smoothing within a window of size 1 over 1Mb scHi-C matrices) and random walk with restarts. scHi-C challenges: variability, sparsity, coverage heterogeneity. Two-step imputation to resolve sparsity, top-ranked interactions after imputation to resolve heterogeneity. Tested on simulated (from bulk Hi-C controlling for sparsity, and pseudobulk) and experimental (Ramani, four human cell lines; Flyamer, mouse zygotes and oocytes; Nagano) scHi-C data. Compared against PCA, HiCRep+MDS, the eigenvector method, the decay profile method. Adjusted Rand Index to test clustering quality. TAD-like structures can be detected in imputed data (TopDom). At least 5k contacts per cell are sufficient. Python package. Input - sparse matrices, 1Mb resolution, or juicer-pre format for custom resolution. <details>
    <summary>Paper</summary>
    Zhou, Jingtian, Jianzhu Ma, Yusi Chen, et al. “Robust Single-Cell Hi-C Clustering by Convolution- and Random-Walk–Based Imputation.” Proceedings of the National Academy of Sciences 116, no. 28 (2019): 14011–18. https://doi.org/10.1073/pnas.1901423116.
</details>

### Compartment detection

- <a name="scghost">[scGHOST](https://github.com/ma-compbio/scGHOST)</a> - single-cell 3D genome subcompartments. Imputed scHi-C contact maps, [Higashi](#higashi) embeddings for cell similarity measures, random walks create sparse graphs that are fed into a graph embedding model generating embeddings for each genomic locus. These embeddings are aligned across chromosomes and clustered to annotate subcompartments. Four components: 1) a sampling procedure motivated by node2vec, 2) a graph node embedding procedure, 3) a clustering process, 4) an alignment procedure. scA1, scA2, scB1, scB2, scB3 annotations, associated with different epigenomic signatures in GM12878 scHi-C and pseudobulk data, tested in IMR90 MERFISH data. scGHOST annotations resolve cell types similar to Higashi but more interpretable. <details>
    <summary>Paper</summary>
    Xiong, Kyle, Ruochi Zhang, and Jian Ma. “scGHOST: Identifying Single-Cell 3D Genome Subcompartments.” Nature Methods 21, no. 5 (2024): 814–22. https://doi.org/10.1038/s41592-024-02230-9.
</details>

### Loop detection

- <a name="scgsloop">[scGSLoop](https://github.com/fzbio/scGSLoop)</a> - chromatin loop calling from scHi-C data. Graph representation of scHi-C data, the proximity-aware constrained variational graph autoencoder (PC-VGAE, GraphSAGE). Optional k-nearest neighborhood imputation. Compared with [SnapHiC](#snaphic), better running time and memory usage, works especially well when the number of cells is low. Better enrichment in H3K27ac, H3K4me3 signals. PyTorch implementation. <details>
    <summary>Paper</summary>
    Wang, Fuzhou, Hamid Alinejad-Rokny, Jiecong Lin, et al. “A Lightweight Framework for Chromatin Loop Detection at the Single-Cell Level.” Advanced Science 10, no. 33 (2023): 2303502. https://doi.org/10.1002/advs.202303502.
</details>

- <a name="snaphic">[SnapHiC](https://github.com/HuMingLab/SnapHiC)</a> - scHi-C analysis pipeline. Identifies chromatin loops at 10kb resolution. Imputes contact probability with the random walk with restart algorithm ([scHiCluster](#schicluster) method, considering the effective fragment size, GC content, mappability, details in Methods), distance-normalizes, applies the paired t-test using global and local background to identify loop candidates, groups the loop candidates using the Rodriguez and Laio's algorithm, and identifies summits within each cluster. Considers global and local background to filter out false positives. Tested on 742 mouse embryonic stem cells, sn-methyl-3C-seq data from 2,869 human prefrontal cortical cells. Compared with HiCCUPS, discovers 4-70 times more cell-type-specific loops, achieves better F1, peak enrichment in APA analysis, CTCF convergent orientation, also detects known long-range interactions. Linking putative target genes and non-coding sequence variants associated with neuropsychiatric disorders. Ground truth for benchmarking: HiCCUPS loops plus long-range interactions from PLAC-seq and HiChIP experiments from mESCs (MAPS pipeline). Compared with FastHiC, FitHiC2, HiC-ACT, on downsampled data. SnapHiC2 - fast reimplementation using a sliding window approach for random walk with restart. Enables data processing at 5kb resolution. <details>
    <summary>Paper</summary>
    Li, Xiaoqi, Lindsay Lee, Armen Abnousi, et al. “SnapHiC2: A Computationally Efficient Loop Caller for Single Cell Hi-C Data.” Computational and Structural Biotechnology Journal 20 (2022): 2778–83. https://doi.org/10.1016/j.csbj.2022.05.046.

    Yu, Miao, Armen Abnousi, Yanxiao Zhang, et al. “SnapHiC: A Computational Pipeline to Identify Chromatin Loops from Single-Cell Hi-C Data.” Nature Methods 18, no. 9 (2021): 1056–59. https://doi.org/10.1038/s41592-021-01231-2.
</details>

### TAD detection

- <a name="scktld">[scKTLD](https://github.com/lhqxinghun/scKTLD)</a> - TAD-like domain identification on single-cell Hi-C data using graph analysis. Hi-C contact matrix as the adjacency matrix, embeds the graph into a low-dimensional space, and uses kernel-based changepoint detection, optimized with Pruned Exact Linear Time (PELT). Four types of TAD detection methods, review of single-cell-specific methods. Experimental bulk (GM12878, K562, downsampled), single-cell Hi-C data, simulated data. ChIP-seq data (CTCF, Rad21, Smc3, H3K4me3) to justify biological relevance. Methods, math. Two hyperparameters, the dimension of the embeddings (128 deemed optimal), the penalty constant in changepoint detection. Normalization (KR or ICE) decreases performance. Compared with 7 TAD callers, including single-cell-specific deTOKI, [scHiCluster](#schicluster), and [Higashi](#higashi). Comparison of TAD sets - adjusted mutual information, measure of concordance, TAD-adjR2. Enrichment in CTCF signal (within 500kb up/down flanking), compactness of TADs (the distribution of IFs within TADs). Boundaries in single-cell Hi-C data are heterogeneous irrespective of cell type, but tend to overlap with boundaries in bulk Hi-C data. <details>
    <summary>Paper</summary>
    Liu, Erhu, Hongqiang Lyu, Yuan Liu, Laiyi Fu, Xiaoliang Cheng, and Xiaoran Yin. “Identifying TAD-Like Domains on Single-Cell Hi-C Data by Graph Embedding and Changepoint Detection.” Bioinformatics 40, no. 3 (2024): btae138. https://doi.org/10.1093/bioinformatics/btae138.
</details>

- <a name="dedoc2">[deDoc2](https://github.com/zengguangjie/deDoc2)</a> - scHi-C hierarchical TAD caller. Two variants, deDoc2.w and deDoc2.s, to predict higher and lower level TLDs. Minimize structural entropy of the whole chromosome or a sliding window. Benchmarked on downsampled, simulated, and experimental scHi-C data, against [Higashi](#higashi), [scHiCluster](#schicluster), deTOKI, SpectralTAD, deDoc, GRiNCH, Insulation Score. Robust to noise, no need for data imputation. <details>
    <summary>Paper</summary>
    Li, Angsheng, Guangjie Zeng, Haoyu Wang, Xiao Li, and Zhihua Zhang. “DeDoc2 Identifies and Characterizes the Hierarchy and Dynamics of Chromatin TAD-Like Domains in the Single Cells.” Advanced Science 10, no. 20 (2023): 2300366. https://doi.org/10.1002/advs.202300366.
</details>

### 3D modeling

- Review of 12 scHi-C 3D modeling methods (Table 1), classified as bulk Hi-C models and scHi-C models. Most scHi-C models are consensus methods. Validation strategies with artificial, simulated datasets, or 3D-FISH. References to scHiC datasets. <details>
    <summary>Paper</summary>
    Banecki, Krzysztof, Sevastianos Korsak, and Dariusz Plewczynski. “Advancements and Future Directions in Single-Cell Hi-C Based 3D Chromatin Modeling.” Computational and Structural Biotechnology Journal 23 (2024): 3549–58. https://doi.org/10.1016/j.csbj.2024.09.026.
</details>

- <a name="dpdchrom">[DPDchrom](https://github.com/polly-code/DPDchrom)</a> - reconstruction of the 3D chromatin conformation from single-cell Hi-C data. Relies on dissipative particle dynamics (DPD). Incorporates the expectation of whether the conformation should be coil-like or globular (at the resolution of 10kb and lower). Explicitly accounts for solvent. Compared with the [Stevens](#stevens2017) method, classical molecular dynamics (CMD) method. Benchmarked on artificial polymer models, DPDchrom performs better at low contact density (up to 95% accuracy). On experimental data - up to 65% accuracy. Propose the Modified Jaccard Index (Methods) to compare 3D structures irrespective of spatial orientation and scale. Many practical aspects and parameters affecting reconstruction accuracy, data sparsity exponentially affects accuracy. [S2 Table](https://doi.org/10.1371/journal.pcbi.1009546.s010) - list of single nucleus Hi-C datasets, [S1 Appendix](https://doi.org/10.1371/journal.pcbi.1009546.s011) - Details of simulation methods and analysis, ORBITA protocol for snHi-C. [Tweet by Pavel Kos](https://twitter.com/PavelKos7/status/1461639123505135617?s=20) <details>
    <summary>Paper</summary>
    Kos, Pavel I., Aleksandra A. Galitsyna, Sergey V. Ulianov, Mikhail S. Gelfand, Sergey V. Razin, and Alexander V. Chertovich. “Perspectives for the Reconstruction of 3D Chromatin Conformation Using Single Cell Hi-C Data.” PLOS Computational Biology 17, no. 11 (2021): e1009546. https://doi.org/10.1371/journal.pcbi.1009546.
</details>

### Simulation

- <a name="schi-csim">[scHi-CSim](https://github.com/zhanglabtools/scHi-CSim)</a> - a single-cell Hi-C simulator (Python), estimates statistical properties from experimental data and generates simulated data closely resembling experimental data (cell type information, biological functions, enhancer-promoter interactions, loops, their statistical significance). Used for clustering benchmarking. <details>
    <summary>Paper</summary>
    Fan, Shichen, Dachang Dang, Yusen Ye, Shao-Wu Zhang, Lin Gao, and Shihua Zhang. “scHi-CSim: A Flexible Simulator That Generates High-Fidelity Single-Cell Hi-C Data for Benchmarking.” Journal of Molecular Cell Biology 15, no. 1 (2023): mjad003. https://doi.org/10.1093/jmcb/mjad003.
</details>

## Papers

- Single-cell Hi-C review, technology overview, analysis steps, challenges, tools. Mapping (split-read alignment, iterative mapping, read clipping, ORBITA), filtering spurious contacts, cells. Analysis, from 3D structure reconstruction, imputation, embedding, to clustering, pseudobulk analysis and AB compartments/TADs calling, deconvolution. <details>
    <summary>Paper</summary>
    Galitsyna, Aleksandra A., and Mikhail S. Gelfand. “Single-Cell Hi-C Data Analysis: Safety in Numbers.” Briefings in Bioinformatics 22, no. 6 (2021): bbab316. https://doi.org/10.1093/bib/bbab316.
</details>

- Review of scHi-C technologies, computational methods. Table 1 - technologies (proximity ligation-based (e.g., sci-Hi-C, Dip-C), ligation-free (e.g., scSPRITE, ChIA-Drop), imaging-based (e.g., Oligopaint, OligoFISSEQ, hiFISH, HIPMap)), number of cells, depth. Data processing (demultiplexing, alignment, binning, filtering, storage, tool - [scHiCExplorer](#schicexplorer)), dimensionality reduction (HiCRep + MDS, [scHiCluster](#schicluster), hypergraph-based [Higashi](#higashi) + [Hyper-SAGNN](#hyper-sagnn)), imputation (scHiCluster, Higashi), challenges in 3D structure modeling, compartment annotation, domain/loop identification. Multi-way interaction analysis methods (MIA-Sig, MATCHA). <details>
    <summary>Paper</summary>
    Zhou, Tianming, Ruochi Zhang, and Jian Ma. “The 3D Genome Structure of Single Cells.” Annual Review of Biomedical Data Science 4, no. 1 (2021): 21–41. https://doi.org/10.1146/annurev-biodatasci-020121-084709.
</details>

- Assessment of Hi-C methods applied to single-cell Hi-C data. Overview of computational analysis of Hi-C data (normalization, A/B compartment, TAD, loop calling, differential analysis), scRNA-seq data properties. Tested on systematically downsampled data and on experimental scHi-C data. HiCNorm performs best for normalization, Insulation Score and fastHiC for TAD and loop calling, respectively. A/B compartments are poorly defined in scHi-C data, TADs can be identified at the single-cell level, aggregation improves TAD detection. Adjusted mutual information and weight similarity for TAD similarity assessment. Other methods, like TAD boundary prediction from epigenomic features.
    - [Table 1 - Methods for TAD identification](https://www.sciencedirect.com/science/article/pii/S1046202319300891?via%3Dihub#t0005)
    - [Table 2 - Methods for chromatin loop identification](https://www.sciencedirect.com/science/article/pii/S1046202319300891?via%3Dihub#t0010).
    <details>
    <summary>Paper</summary>
    Li, Xiao, Ziyang An, and Zhihua Zhang. “Comparison of Computational Methods for 3D Genome Analysis at Single-Cell Hi-C Level.” Methods 181–182 (2020): 52–61. https://doi.org/10.1016/j.ymeth.2019.08.005.
    </details>

- scHi-C, review of the technology and six papers that generated scHi-C data. <details>
    <summary>Paper</summary>
    Ulianov, Sergey V., Kikue Tachibana-Konwalski, and Sergey V. Razin. “Single-Cell Hi-C Bridges Microscopy and Genome-Wide Sequencing Approaches to Study 3D Chromatin Organization.” BioEssays 39, no. 10 (2017): 1700104. https://doi.org/10.1002/bies.201700104.
</details>

### Clustering, embedding

- <a name="schic-topics">Topic modeling</a> (Latent Dirichlet allocation, LDA) on sciHi-C data. 4D Nucleome datasets, 500kb resolution, newly generated data from GM12878, H1ESC, HFF, IMR90, HAP1 cells, >19,000 cells. Preprocessing and converting 500kb scHi-C matrices to locus-pairs (LPs), then tSNE. Cell-topics, LP-topics representation. Topics can capture A/B compartments. LDA using the cisTopic package, procedure for selecting the number of topics. Comparison with [scHiCluster](#schicluster), similar performance. <details>
    <summary>Paper</summary>
    Kim, Hyeon-Jin, Galip Gürkan Yardımcı, Giancarlo Bonora, et al. “Capturing Cell Type-Specific Chromatin Compartment Patterns by Applying Topic Modeling to Single-Cell Hi-C Data.” PLOS Computational Biology 16, no. 9 (2020): e1008173. https://doi.org/10.1371/journal.pcbi.1008173.
</details>

- Embedding of scHi-C data. HiCRep with MDS performs best. Contact Probability Function as a means to compare Hi-C matrices. Methods for evaluating reproducibility also can be used to compare matrices, details of HiCRep, GenomeDISCO, HiC-Spector methods. Description of scHi-C datasets and their arrangement by cell cycle stage. 5K total reads per scHi-C matrix are sufficient for proper embedding. <details>
    <summary>Paper</summary>
    Liu, Jie, Dejun Lin, Galip Gürkan Yardımcı, and William Stafford Noble. “Unsupervised Embedding of Single-Cell Hi-C Data.” Bioinformatics 34, no. 13 (2018): i96–104. https://doi.org/10.1093/bioinformatics/bty285.
</details>

### Technologies, data

- Single-cell 3D diploid chromatin conformation capture of human and mouse cerebellar cells (granule and Purkinje) across lifespan, coupled with simultaneous profiling of transcriptome and chromatin accessibility (integration with LIGER). Two 3D technologies: population-scale Dip-C (Pop-C) leverages the whole-genome sequencing capability of Dip-C; vDip-C enables genomic profiling of rare cell populations (Purkinje) using a single viral vector containing a cell type–specific promoter, an ultrabright, fixation-resistant, monomeric fluorescent protein, and a nuclear membrane localization sequence. Granule cells show large structural transformation over the lifespan. scA/B generally correlates with cell type-specific gene expression. Raw and processed data at [PRJNA933352](https://www.ncbi.nlm.nih.gov/bioproject/?term=PRJNA933352) and [GSE246785](https://www.ncbi.nlm.nih.gov/geo/query/acc.cgi?acc=GSE246785) (ArchR objects, contacts in text/pairs format). <details>
    <summary>Paper</summary>
    Tan, Longzhi, Jenny Shi, Siavash Moghadami, et al. “Lifelong Restructuring of 3D Genome Architecture in Cerebellar Granule Cells.” Science 381, no. 6662 (2023): 1112–19. https://doi.org/10.1126/science.adh3253.
</details>

- <a name="scsprite">[scSPRITE](https://github.com/caltech-bioinformatics-resource-center/Guttman_Ismagilov_Labs)</a> - single-cell split-pool recognition of interactions by tag extension technology. Two triple-sets of split-pool barcoding, nuclear and spatial, DNA phosphate modified (DMP), odd, and even tagging. Paired-end sequencing, read 1 has genomic DNA and the DMP tag, read 2 has other 5 tags. Applied to >1000 mESC nuclei. Captures multi-way interactions, detects chromosome territories, A/B compartments, TADs (heterogeneous), long-range interactions organized around various nuclear bodies. Highly correlated with bulk SPRITE data. Captures >30-fold more contacts than scHi-C with <10-fold reads. [GEO GSE154353](https://www.ncbi.nlm.nih.gov/geo/query/acc.cgi?acc=GSE154353) - processed single-cell and ensemble matrices. [GitHub](https://github.com/caltech-bioinformatics-resource-center/Guttman_Ismagilov_Labs) - a Snakemake workflow for data processing. <details>
    <summary>Paper</summary>
    Arrastia, Mary V., Joanna W. Jachowicz, Noah Ollikainen, et al. “Single-Cell Measurement of Higher-Order 3D Genome Organization with scSPRITE.” Nature Biotechnology 40, no. 1 (2022): 64–73. https://doi.org/10.1038/s41587-021-00998-1.
</details>

- [Dip-C](#dipc) - diploid chromatin conformation capture, MALBAC-DT - multiple annealing and looping-based amplification cycles for digital transcriptomics. Single-cell 3D genomic (3646 cells) and transcriptomic (3517 cells) data of developing (7 time points post-natal) mouse brain (cortex and hippocampus). 3D genome separates cells into 13 structure types. Three main lineages: neurons, astrocytes, oligodendrocytes. Correlating gene cell type-specific expression with A/B compartmentalization helps to integrate gene expression and the 3D structure. WGCNA modules of correlated genes, dynamics of those modules across time. Integration with published 3D genome, transcriptome, methylome, and chromatin accessibility data. A major 3D genome transformation between P7 (postnatal day 7) and P28 days, genetics determines 3D structure irrespective of sensory stimuli (visual cortex in dark-reared animals), many more in the text. Data processed with [dip-c](#dip-c) and [hickit](#hickit). [Processed MALBAC-DT and Dip-C data](https://www.ncbi.nlm.nih.gov/geo/query/acc.cgi?acc=GSE162511). References to other published data in the "Key resources" table. <details>
    <summary>Paper</summary>
    Tan, Longzhi, Wenping Ma, Honggui Wu, et al. “Changes in Genome Architecture and Transcriptional Dynamics Progress Independently of Sensory Experience during Post-Natal Brain Development.” Cell 184, no. 3 (2021): 741–758.e17. https://doi.org/10.1016/j.cell.2020.12.032.
</details>

- Single-nucleus Hi-C data (scHi-C) of 88 Drosophila BG3 cells. 2-5M paired-end reads per cell, 10kb resolution. ORBITA pipeline to eliminate the effect of Phi29 DNA polymerase template switching. Chromatin compartments approx. 1Mb in size, non-hierarchical conserved TADs can be detected. Lots of biology, integration with other omics data. Raw and processed data in .cool format at [GEO GSE131811](https://www.ncbi.nlm.nih.gov/geo/query/acc.cgi?acc=GSE131811) <details>
    <summary>Paper</summary>
    Ulianov, Sergey V., Vlada V. Zakharova, Aleksandra A. Galitsyna, et al. “Order and Stochasticity in the Folding of Individual Drosophila Genomes.” Nature Communications 12, no. 1 (2021): 41. https://doi.org/10.1038/s41467-020-20292-z.
</details>

- Paternal and maternal scHi-C, embryonic mouse cells. Comparison of TADs, loops, compartments, association with epigenomic marks. Two waves of genome assembly. [GSE129029](https://www.ncbi.nlm.nih.gov/geo/query/acc.cgi?acc=GSE129029) - 1015 mouse cell matrices. <details>
    <summary>Paper</summary>
    Collombet, Samuel, Noémie Ranisavljevic, Takashi Nagano, et al. “Parental-to-Embryo Switch of Chromosome Organization in Early Embryogenesis.” Nature 580, no. 7801 (2020): 142–46. https://doi.org/10.1038/s41586-020-2125-z.
</details>

- <a name="dipc">**Dip-C**</a> technology for single-cell Hi-C, multiplex end-tagging amplification (META). Detects ~5 times more contacts. Possible to make haplotype-separated Hi-C maps, detect CNVs, resolve X-chromosome inactivation. ~10kb-resolution Hi-C matrices, 3D genome reconstruction at 20kb resolution. PCA on chromatin compartments separates cell types. Comparison with Nagano data, bulk Gm12878 Hi-C. Tools to analyze the data: [dip-c](#dip-c), [hickit](#hickit). [Processed data: Gm12878, 17 cells, PBMC, 18 cells](https://www.ncbi.nlm.nih.gov/geo/query/acc.cgi?acc=GSE117876). <details>
    <summary>Paper</summary>
    Tan, Longzhi, Dong Xing, Chi-Han Chang, Heng Li, and X. Sunney Xie. “Three-Dimensional Genome Structures of Single Diploid Human Cells.” Science 361, no. 6405 (2018): 924–28. https://doi.org/10.1126/science.aat5641.
</details>

- scHi-C protocol evaluation (Flyamer, Stevens, Nagano, Ramani). 100kb data. Practical observations, code for processing the data. [NucProcess](#nuc_processing) - Python toolkit for processing scHi-C-seq data. <a name="nucdynamics">[NucDynamics](https://github.com/tjs23/nuc_dynamics)</a> - calculating genome structures from scHi-C data, explanation of read alignment/filtering at restriction fragment resolution. <details>
    <summary>Paper</summary>
    Lando, David, Tim J. Stevens, Srinjan Basu, and Ernest D. Laue. “Calculation of 3D Genome Structures for Comparison of Chromosome Conformation Capture Experiments with Microscopy: An Evaluation of Single-Cell Hi-C Protocols.” Nucleus 9, no. 1 (2018): 190–201. https://doi.org/10.1080/19491034.2018.1438799.
</details>

- Single-cell Hi-C, mouse embryonic stem cells, diploid and haploid, over cell cycle, 45 samples. [Data on GEO](https://www.ncbi.nlm.nih.gov/geo/query/acc.cgi?acc=GSE94489)
    - Haploid single cell Hi-C processed counts from Nagano et al. were obtained from the Tanay lab, [schic_hap_2i_adj_files.tar.gz](https://schic2.s3.eu-west-1.amazonaws.com/schic_hap_2i_adj_files.tar.gz) and [schic_hap_serum_adj_files.tar.gz](https://schic2.s3.eu-west-1.amazonaws.com/schic_hap_serum_adj_files.tar.gz). Only cells with a total of 100,000 reads or more were used. Data were further filtered using HiFive single cell Hi-C filters. This involved removing fragment ends (fends) with no interactions, fends smaller than 21 bp or larger than 10 Kb, and all fends not originating from chromosomes 1 through 19 or X. Next, because only haploid cell data were used any fend with more than two interactions was removed and fends with exactly two interactions were removed if the interactions occurred with partner fends more than 40 fends apart; otherwise, the longer of the two interactions was kept. Finally, fends were partitioned into 1 Mb bins. (from Luperchio et al., “The Repressive Genome Compartment Is Established Early in the Cell Cycle before Forming the Lamina Associated Domains,” https://doi.org/10.1101/481598)
    - [scHiC 2.0: Sequence and analysis pipeline of single-cell Hi-C datasets](https://github.com/tanaylab/schic2)
    <details>
    <summary>Paper</summary>
    Nagano, Takashi, Yaniv Lubling, Csilla Várnai, et al. “Cell-Cycle Dynamics of Chromosomal Organization at Single-Cell Resolution.” Nature 547, no. 7661 (2017): 61–67. https://doi.org/10.1038/nature23001.
    </details>

- <a name="snhic">**snHi-C**</a> method, single-nucleus Hi-C that provides >10-fold more contacts per cell than the previous method. Omitted biotin incorporation and enrichment for ligated fragments steps. Applied to mouse oocyte-to-zygote transition, separately for maternal and paternal genomes (different patterns of chromatin reorganization, A/B compartments present in paternal nuclei only). Single cells have variable chromatin structure, but global patterns emerge when averaging. Changes in slope of the distance-dependent decay. TADs and loops may be generated by different mechanisms than compartments. Decrease in loop, TAD, and compartment strength during maturation. hiclib data processing, lavaburst for TAD identification. [Data, pooled sparse contact matrices (individual samples available under their own GSM accessions)](https://www.ncbi.nlm.nih.gov/geo/query/acc.cgi?acc=GSE80006) <details>
    <summary>Paper</summary>
    Flyamer, Ilya M., Johanna Gassler, Maxim Imakaev, et al. “Single-Nucleus Hi-C Reveals Unique Chromatin Reorganization at Oocyte-to-Zygote Transition.” Nature 544, no. 7648 (2017): 110–14. https://doi.org/10.1038/nature21711.
</details>

- <a name="stevens2017">Eight single-cell Hi-C datasets</a>, 100kb resolution. TADs are dynamic, A/B compartments, LADs, enhancers/promoters are consistent. 3D clustering of active histone marks, highly expressed genes. Co-expression of genes within TAD boundaries. Supplementary material has processing pipeline description, [nuc_processing](#nuc_processing). [Videos](http://www.nature.com/nature/journal/v544/n7648/full/nature21429.html#supplementary-information) <details>
    <summary>Paper</summary>
    Stevens, Tim J., David Lando, Srinjan Basu, et al. “3D Structures of Individual Mammalian Genomes Studied by Single-Cell Hi-C.” Nature 544, no. 7648 (2017): 59–64. https://doi.org/10.1038/nature21429.
</details>

- single-cell combinatorial indexed Hi-C protocol, exploratory data analysis, PCA, QC and filtering steps. Some experiments contained a mixture of human and mouse cells. Four human cell lines, HeLa S3, HAP1, K562, and GM12878. These cell lines are distributed over five sequencing libraries labeled as ml1, ml2, ml3, pl1, pl2, where pairs ml1 and ml2, and pl1 and pl2 are sequencing experiments with the same library preparations, respectively, and hence present different batches. >10,000 cells. [GEO GSE84920](https://www.ncbi.nlm.nih.gov/geo/query/acc.cgi?acc=GSE84920) <details>
    <summary>Paper</summary>
    Ramani, Vijay, Xinxian Deng, Ruolan Qiu, et al. “Massively Multiplex Single-Cell Hi-C.” Nature Methods 14, no. 3 (2017): 263–66. https://doi.org/10.1038/nmeth.4155.
</details>

- Single-cell Hi-C, protocol. 10 cells analyzed individually and as an ensemble. Large domains are stable, within-domain interactions are stochastic. Active marks correlate with enrichment of trans-chromosomal contacts. [Data: Mouse Th1 cells, 11 samples](https://www.ncbi.nlm.nih.gov/geo/query/acc.cgi?acc=GSE48262). <details>
    <summary>Paper</summary>
    Nagano, Takashi, Yaniv Lubling, Tim J. Stevens, et al. “Single-Cell Hi-C Reveals Cell-to-Cell Variability in Chromosome Structure.” Nature 502, no. 7469 (2013): 59–64. https://doi.org/10.1038/nature12593.
</details>

- Four scHi-C datasets (Kim2020, Li2019, Ramani2017, and Lee2019) can be downloaded using the [BandNorm](#bandnorm) package's function [download_schic](https://sshen82.github.io/BandNorm/reference/download_schic.html). Alternatively, [direct download](http://pages.stat.wisc.edu/~sshen82/bandnorm/)

#### scHi-C multi-omics

- <a name="schicar">[scHiCAR](https://github.com/DiaoLab/scHiCAR)</a> - single-cell Hi-C, ATAC-seq, mRNA profiling. Plate-based, combinatorial barcoding, five steps, split-pool to attach four barcodes (2.69% collision rate). Cell types identified from ATAC-seq portion. Chromatin interactions come from open chromatin only. 5kb data. Comparable to bulk HiCAR, in situ Hi-C. [scDeepLUCIA](http://junglab.kaist.ac.kr/Dataset/scDeepLUCIA/) loop caller. Applied to 1.62 million mouse brain cells (two replicates), reanalyzed previous GM12878 and H1 hES cells. Raw data [GSE305889](https://www.ncbi.nlm.nih.gov/geo/query/acc.cgi?acc=GSE305889), processed data [Zenodo](https://zenodo.org/records/18196031). <details>
    <summary>Paper</summary>
    Wei, Xiaolin, Yueyuan Xu, Dongchan Yang, et al. “Trimodal Single-Cell Profiling of Transcriptome, Epigenome and 3D Genome in Complex Tissues with scHiCAR.” Nature Biotechnology, ahead of print, February 19, 2026. https://doi.org/10.1038/s41587-026-03013-7.
</details>

- [Single-cell DNA methylation (snmC-seq3) and 3D genome architecture (snm3C-seq) in the human brain](http://neomorph.salk.edu/hba/). Additional snRNA-seq and snATAC-seq. 517K cells from 46 regions of three adult male brains. Epigenome-based classification of brain cell types, comparison of neurons and non-neurons in terms of loops, domains, compartments, differentially expressed genes, methylation patterns, association among modalities. Data at [GEO GSE215353](https://www.ncbi.nlm.nih.gov/geo/query/acc.cgi?acc=GSE215353), at [Brain initiative](https://cellxgene.cziscience.com/collections/fdebfda9-bb9a-4b4b-97e5-651097ea07b0) (download and visualize). Tools: [scHiCluster](https://zhoujt1994.github.io/scHiCluster/hba/intro.html), [GitHub1](https://github.com/lhqing/cemba_data), [GitHub2](https://github.com/lhqing/ALLCools), [GitHub3](https://github.com/jksr/human-brain-atlas-code). [Supplementary tables](http://neomorph.salk.edu/hba/tables/) include differential loops between major cell types, candidate cis-regulatory elements. <details>
    <summary>Paper</summary>
    Tian, Wei, Jingtian Zhou, Anna Bartlett, et al. “Single-Cell DNA Methylation and 3D Genome Architecture in the Human Brain.” Science 382, no. 6667 (2023): eadf5357. https://doi.org/10.1126/science.adf5357.
</details>

- <a name="hires">HiRES</a> technology, Hi-C and RNA-seq employed simultaneously. Single-cell Hi-C and RNA-seq profiling from the same cells. Single-cell 3D structures depend on cell cycle but also diverge in a cell type-specific manner. Interactions between B compartments increase during development. 3D changes occur before transcriptional changes. Brain cells and developing mouse embryos, between day 7 (E7.0) and E11.5. 20kb resolution, agrees with Dip-C. SimpleDiff pipeline for differential chromatin interaction analysis (Wilcoxon on distance-specific Z-score-transformed contacts between groups of cells), excitatory vs. inhibitory adult mouse brain neuron analysis. [GSE223917](https://www.ncbi.nlm.nih.gov/geo/query/acc.cgi?acc=GSE223917) - processed data, [description](GSE223917/README.md). Processing [Scripts](https://zenodo.org/records/7691903), Python, R, command line. <details>
    <summary>Paper</summary>
    Liu, Zhiyuan, Yujie Chen, Qimin Xia, et al. “Linking Genome Structures to Functions by Simultaneous Single-Cell Hi-C and RNA-Seq.” Science 380, no. 6649 (2023): 1070–76. https://doi.org/10.1126/science.adg3797.
</details>

- <a name="sn-m3c-seq">**sn-m3C-seq**</a> - single-nucleus methyl-3C sequencing, extension of snmC-seq2 method, DpnII digestion, fluorescence-activated nuclei sorting, and subsequent bisulfite conversion. Cell types can be distinguished by hierarchical clustering (mouse cell types, 4238 human prefrontal cortex cells separated into 14 populations - Astro, Endo, L2/3, L4, L5, L6, MG, MP, Ndnf, ODC, OPC, Pvalb, Sst, Vip, originating from two donors with ages of 21 and 29 years and in a total of five sequencing libraries). TAURUS-MH pipeline, outperforms BWA-METH. sn-m3C-seq methylation correlates well with bulk and single-cell methylation measures. More Hi-C contacts than published datasets. Comparing brain cell subpopulations, chromatin interactions overlap, methylation differs, hypomethylation is associated with increased interactions, differential domain boundaries are associated with differential methylation. [mESC data (raw FASTQ, >600 samples, >60Gb)](https://www.ncbi.nlm.nih.gov/geo/query/acc.cgi?acc=GSE124391), [human brain data (raw FASTQ, >4K samples, >700Gb)](https://www.ncbi.nlm.nih.gov/geo/query/acc.cgi?acc=GSE130711), [.cool 10Mb resolution files](https://salkinstitute.app.box.com/s/fp63a4j36m5k255dhje3zcj5kfuzkyj1/folder/82405563291). [Protocol](https://protocolexchange.researchsquare.com/article/fbc07d40-d794-4cfc-9e7c-294aafbefc10/v1). [Interactive methylation data](http://neomorph.salk.edu/snm3Cseq_human_FC.php), [Hi-C data](https://dixon.salk.edu/projects/snm3Cseq/). [Code scripts](https://github.com/dixonlab/scm3C-seq), [TAURUS-MH pipeline](https://github.com/dixonlab/Taurus-MH), [Twitter](https://twitter.com/Jesse_R_Dixon/status/1171099343236919296?s=03) <details>
    <summary>Paper</summary>
    Lee, Dong-Sung, Chongyuan Luo, Jingtian Zhou, et al. “Simultaneous Profiling of 3D Genome Structure and DNA Methylation in Single Human Cells.” Nature Methods 16, no. 10 (2019): 999–1006. https://doi.org/10.1038/s41592-019-0547-z.
</details>

- <a name="methyl-hic">**Methyl-HiC**</a> - in situ Hi-C and WGBS. mESC cells cultured in serum and leukemia inhibitory factor (LIF) condition (serum mESCs: serum 1 and serum 2) and mESCs cultured in LIF with GSK3 and MEK inhibitors (2i) condition. Comparable Hi-C matrices, TADs. 20% fewer CpGs overall, more CpGs in open chromatin. Proximal CpGs correlate irrespective of loop anchors, weaker for inter-chromosomal interactions. Application to single-cell, mouse ESCs under different conditions. Relevant clustering, cluster-specific genes. Methods for wet-lab and computational processing. [Bulk (replicates) and single-cell Methyl-HiC data](https://www.ncbi.nlm.nih.gov/geo/query/acc.cgi?acc=GSE119171). [Scripts](https://bitbucket.org/dnaase/bisulfitehic/src/master/), Bhmem pipeline to map bisulfite-converted reads, Juicer pipeline for processing, VC normalization, HiCRep at 1Mb matrix similarity. <details>
    <summary>Paper</summary>
    Li, Guoqiang, Yaping Liu, Yanxiao Zhang, et al. “Joint Profiling of DNA Methylation and Chromatin Architecture in Single Cells.” Nature Methods 16, no. 10 (2019): 991–93. https://doi.org/10.1038/s41592-019-0502-z.
</details>

#### Imaging

- Single-cell level massively multiplexed FISH (MERFISH, sequential genome imaging) to measure 3D genome structure in the context of gene expression and nuclear structures. Approx. 650 loci, 50kb resolution, on chr21 10.4-46.7Mb from the hg38 genome assembly, IMR90 cells, population average from approx. 12K chr21 copies, multiple rounds of hybridization. Investigation of TADs, A/B compartments, 87% agreement with bulk Hi-C. Association with cell type markers, transcription. Genome-scale imaging using barcodes, 1041 30kb loci covering autosomes and chrX of IMR90, over 5K cells, 5 replicates. [Processed multiplexed FISH data and more, TXT format](https://zenodo.org/record/3928890), [GitHub](https://github.com/ZhuangLab/Chromatin_Analysis_2020_cell) <details>
    <summary>Paper</summary>
    Su, Jun-Han, Pu Zheng, Seon S. Kinrot, Bogdan Bintu, and Xiaowei Zhuang. “Genome-Scale Imaging of the 3D Organization and Transcriptional Activity of Chromatin.” Cell 182, no. 6 (2020): 1641–1659.e26. https://doi.org/10.1016/j.cell.2020.07.032.
</details>

- <a name="chromatin-tracing">[Chromatin tracing](https://github.com/BogdanBintu/ChromatinImaging)</a> - Super-resolution imaging technology, reconstruction of 3D structure in single cells at 30kb resolution, 1.2Mb region of Chr21 in IMR90 cells. Distance maps obtained by microscopy show small distances for loci within, and larger between, TADs. TAD-like structures exist in single cells. 2.5Mb region of Chr21 in HCT116 cells, cohesin depletion does not abolish TADs, only alters their preferential positioning. Multi-point (triplet) interactions are prevalent. TAD boundaries are highly heterogeneous in single cells. Diffraction-limited and STORM (stochastic optical reconstruction microscopy) imaging. [GitHub](https://github.com/BogdanBintu/ChromatinImaging) <details>
    <summary>Paper</summary>
    Bintu, Bogdan, Leslie J. Mateo, Jun-Han Su, et al. “Super-Resolution Chromatin Tracing Reveals Domains and Cooperative Interactions in Single Cells.” Science 362, no. 6413 (2018): eaau1783. https://doi.org/10.1126/science.aau1783.
</details>

- [Parser of multiplexed single-cell imaging data from Bintu et al. 2018 and Su et al. 2020](https://github.com/agalitsyna/DPDchrom_input_parser) - Takes 3D coordinates of the regions as input and writes the distance and contact matrices for these datasets.
