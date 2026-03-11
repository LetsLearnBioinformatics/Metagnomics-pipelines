# Metagnomics-pipelines
A curated collection of popular metagenomics analysis pipelines to help researchers easily discover and compare available workflows for metagenomic data analysis.

Metagenomic datasets require multiple computational steps such as quality control, taxonomic classification, functional annotation, genome assembly, binning, and genome reconstruction. Several automated workflows have been developed to streamline these analyses.

This repository compiles **popular metagenomic pipelines in one place** to help researchers easily discover and compare available workflows.

# Overview

Metagenomics pipelines integrate multiple bioinformatics tools into **automated and reproducible workflows**. These pipelines simplify complex analyses by handling tasks such as:

- Read preprocessing and quality filtering
- Host contamination removal
- Taxonomic profiling
- Functional annotation
- Metagenome assembly
- Genome binning
- Reconstruction of metagenome-assembled genomes (MAGs)
- Visualization and reporting

These workflows are widely used in **microbiome research, environmental genomics, pathogen surveillance, and microbial ecology**.

# Available Pipelines

## General Metagenomics Pipelines

### SqueezeMeta
Fully automated pipeline for metagenomic and metatranscriptomic analysis including **assembly, binning, taxonomic classification, and functional annotation**.

https://github.com/jtamames/SqueezeMeta


### MAGNETO
Workflow designed for **metagenome assembly, genome binning, and reconstruction of metagenome-assembled genomes (MAGs)**.

https://github.com/ArnaudBelcour/magneto


### MetaFlowX
Integrated pipeline for **metagenomic data analysis including taxonomic profiling, functional annotation, and visualization**.

https://github.com/01life/MetaFlowX


### Sunbeam
Extensible and reproducible pipeline for **quality control, taxonomic classification, and metagenomic analysis**.

https://github.com/sunbeam-labs/sunbeam


### ATLAS
Snakemake workflow for **assembly, annotation, and genome binning of metagenomic datasets**.

https://github.com/metagenome-atlas/atlas


### nf-core/mag
Community-curated pipeline for **assembly, binning, and annotation of metagenomic data**.

https://github.com/nf-core/mag


### YAMP
Container-based workflow for **reproducible metagenomics analysis**.

https://github.com/alesssia/YAMP


## MAG Reconstruction Pipelines

### MetaWRAP
Modular pipeline supporting **metagenomic assembly, binning, bin refinement, and MAG reconstruction**.

https://github.com/bxlab/metaWRAP


### Autometa
Automated workflow for **extracting microbial genomes from shotgun metagenomes**.

https://github.com/KwanLab/Autometa


## Functional Metagenomics Pipelines

### metaFun
Pipeline for **functional annotation and metabolic pathway analysis of metagenomic datasets**.

https://github.com/metafun/metafun


## Viral Metagenomics Pipelines

### EsViritu
Pipeline designed for **identifying and analyzing viral sequences from metagenomic datasets**.

https://github.com/np-core/esViritu


# Pipeline Feature Overview

| Pipeline | Assembly | Binning | Taxonomy | Functional | Viral |
|---------|----------|---------|----------|-----------|------|
| SqueezeMeta | ✓ | ✓ | ✓ | ✓ | ✗ |
| MAGNETO | ✓ | ✓ | ✓ | ✓ | ✗ |
| MetaFlowX | ✓ | ✓ | ✓ | ✓ | ✗ |
| Sunbeam | ✓ | Optional | ✓ | Optional | ✗ |
| ATLAS | ✓ | ✓ | ✓ | ✓ | ✗ |
| nf-core/mag | ✓ | ✓ | ✓ | ✓ | ✗ |
| YAMP | ✓ | ✗ | ✓ | ✓ | ✗ |
| MetaWRAP | ✓ | ✓ | ✓ | ✓ | ✗ |
| Autometa | ✓ | ✓ | ✓ | ✓ | ✗ |
| metaFun | ✗ | ✗ | ✗ | ✓ | ✗ |
| EsViritu | ✗ | ✗ | ✓ | ✗ | ✓ |

# Contribution

Contributions are welcome.

If you would like to add additional metagenomics pipelines:

1. Fork this repository
2. Add the pipeline with a short description and repository link
3. Submit a Pull Request

# Acknowledgement

We acknowledge the developers and research groups who created these pipelines, enabling the scientific community to efficiently analyze metagenomic datasets.

