# HICTDA-study-data
Processed Hi-C data and persistent-homology results underlying the HICTDA study, including multiscale contact and distance matrices, topological features, and source data for reported analyses.

## Overview

This repository contains the processed data, persistent-homology results, and source data underlying the analyses and figures reported in the HICTDA study. The study applies multiscale persistent homology to Hi-C chromatin contact maps to characterize the high-dimensional topological organization of genomic regions and identify persistent structural features associated with Topologically Associating Domains (TADs).

## Original Hi-C Data

The original Hi-C interaction data were obtained from the ENCODE Consortium for the human lymphoblastoid cell line GM12878.

- **ENCODE accession:** ENCFF718AWL
- **Aliases**: erez-aiden:NCD-combined-GM12878-in-situ-hic-30
- **Organism:** Homo sapiens
- **Genome assembly:** hg19
- **Data format:** `.hic`
- **Data repository:** ENCODE
- **File size**: 37.2 GB

The original Hi-C dataset is publicly available from the ENCODE Consortium and is not redistributed in this repository. Users should retrieve the original dataset directly from ENCODE using accession **ENCFF718AWL** from https://www.encodeproject.org/files/ENCFF718AWL/

## Analysis:
The Hi-C contact data were queried programmatically using the hic-straw application programming interface (API) and extracted at the spatial resolutions and genomic coordinate windows specified in the associated study.

Primary Chromosome Analyzed: chr4 and chr3

## Repository Contents

The dataset contains processed Hi-C contact matrices, derived distance matrices, persistent-homology outputs files generated during the study.

**Chromosome 4, 500-kb Analysis**

The dataset contains the chromosome 4, 500-kb resolution matrices used for analysis:

GM12878_chr4_500kb_KR_HiC.csv

chr4_500kb_observed_matrix.csv

chr4_500kb_corr_matrix.csv

chr4_500kb_compartments_pc1_pc2.csv

**Hi-C Contact and Distance Matrices**

The following files contain processed Hi-C contact matrices and corresponding distance-like matrices used for topological analysis:

2 Mb chr4_hic_contact_matrix.csv

2 Mb chr4_hic_distance_matrix.csv

3 Mb chr4_hic_contact_matrix.csv

3 Mb chr4_hic_distance_matrix.csv

5 Mb chr4_hic_contact_matrix.csv

5 Mb chr4_hic_distance_matrix.csv

10 Mb chr4_hic_contact_matrix.csv

10 Mb chr4_hic_distance_matrix.csv

25 Mb chr4_hic_contact_matrix.csv

25 Mb chr4_hic_distance_matrix.csv

50 Mb chr3_hic_contact_matrix.csv

50 Mb chr3_hic_distance_matrix.csv

50 Mb chr4_hic_contact_matrix.csv

50 Mb chr4_hic_distance_matrix.csv

These files represent the processed Hi-C contact maps and the corresponding distance representations used as inputs for persistent-homology analysis at different genomic scales.

**Persistent-Homology Results**

For each analyzed genomic region, the corresponding persistent-homology data are provided as CSV files:

2 Mb chr4_persistent_homology_data.csv

3 Mb chr4_persistent_homology_data.csv

5 Mb chr4_persistent_homology_data.csv

10 Mb chr4_persistent_homology_data.csv

25 Mb chr4_persistent_homology_data.csv

50 Mb chr3_persistent_homology_data.csv

50 Mb chr4_persistent_homology_data.csv

## Analysis Code

The analysis code used to process the Hi-C data and generate the results is available in the associated GitHub repository: https://github.com/Alamino90/HICTDA-study

The HICTDA software package is available under MIT LICENSE separately in: https://github.com/Alamino90/HICTDA

The package is also distributed through PyPI: https://pypi.org/project/hictda/

## Software Archive

The HICTDA software package is archived on Zenodo: https://doi.org/10.5281/zenodo.21959829

## Reproducibility

The files in this dataset are provided to support reproduction and independent verification of the quantitative analyses reported in the associated manuscript.

To reproduce the analysis, users should:

Obtain the original Hi-C dataset from ENCODE using accession ENCFF718AWL.
Follow the processing and analysis workflow provided in the HICTDA-study code repository.
Generate the corresponding Hi-C contact and distance matrices.
Apply the HICTDA persistent-homology workflow.
Compare the resulting persistence data and numerical outputs with the files provided in this dataset.

## Data Availability

The original Hi-C dataset is publicly available from the ENCODE Consortium under accession ENCFF718AWL. The processed Hi-C matrices, derived distance matrices, persistent-homology results, and associated numerical data generated during the study are provided in this dataset.

## License

The data and derived numerical datasets in this repository are released under the Creative Commons Attribution 4.0 International (CC BY 4.0) license.

The HICTDA software and associated source code are distributed separately under the MIT License.

## Dataset DOI

[https://doi.org/10.5281/zenodo.22063179]
