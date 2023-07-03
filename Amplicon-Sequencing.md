# GL4U: Amplicon Sequencing

### Page contents

- [About](#about)
- [What you need to do to use these materials](#what-you-need-to-do-to-use-these-materials)
- [Current GL4U amplicon sequencing materials](#current-gl4u-amplicon-sequencing-materials)
- [Environment setup instructions](#environment-setup-instructions)
- [GL4U amplicon sequencing bootcamps](#gl4u-amplicon-sequencing-bootcamps)

## About

Amplicon sequencing involves the targeted amplification of specific genomic regions. Often regions that enable delineation between different organisms are targeted. It is a common approach used in microbial ecology to try to identify which microbes are present in a system. 

This page holds links to download the current GL4U training materials for amplicon sequencing, instructions to set up the required environments to utilize the materials, and links to bootcamps GL4U has held.

---

## What you need to do to use these materials


---


## Current GL4U amplicon sequencing materials

The lecture and Jupyter notebooks are maintained at ***this github repository***, but can also be downloaded by clicking the links below.

- Amplicon sequencing lecture materials
  - ***Overview of amplicon sequencing (pdf)***
  - ***Amplicon sequencing processing and analysis appendix (pdf)***

- Amplicon sequencing notebooks
  - The introductory notebooks can be downloaded as a zip file by clicking ***here***. 
    - Note: If planning to use the ACCESS setup instructions below, they will be included in the setup detailed, and do not need to be downloaded separately from here.

---

## Environment setup instructions

### Using cloud-computing for large groups

- [This page](amplicon-access-request-and-setup) details how to request cloud-computing resources from ACCESS, as well as how to set them up for running the GL4U amplicon notebooks.

### Individual conda environment

These training materials can be run on a typical laptop, and [conda](https://docs.conda.io/en/latest/) can be used as one way to set up the required environment as follows.

#### 1. Installing conda and mamba
We recommend installing a Miniconda, Python3 version appropriate for your system. A walkthrough of doing this installation can be found [here](https://astrobiomike.github.io/unix/conda-intro#getting-and-installing-conda).

Once conda is installed on your system, we recommend installing [mamba](https://github.com/mamba-org/mamba#mamba), as it generally allows for much faster conda installations:

```bash
conda install -n base -c conda-forge mamba
```

#### 2. Creating the environment for the GL4U amplicon sequencing notebooks
With conda installed and active, this command will create the required environment for running the GL4U amplicon sequencing notebooks:

```bash
mamba create -n GL4U-amplicon -y -c conda-forge -c bioconda -c defaults jupyterlab=3.6.0 bash_kernel=0.9.0 \
             r-irkernel=1.3.2 coreutils=9.1 r-base=4.1.3 r-tidyverse=1.3.2 r-vegan=2.6_4 r-dendextend=1.16.0 \
             bioconductor-dada2=1.22.0 bioconductor-decipher=2.22.0 bioconductor-phyloseq=1.38.0 \
             bioconductor-deseq2=1.34.0 fastqc=0.11.9 multiqc=1.12 jupyter_contrib_nbextensions=0.7.0
```

And after it finishes, the environment can be activated with the following:

```bash
conda activate GL4U-amplicon
```

#### 3. Downloading the notebooks and launching the Jupyter environment

The following code block will move us to our home location and download the notebooks:

```bash
cd ~
curl -LO [PENDING]
```

#### 4. Launching Jupyter Lab

```bash
jupyter lab
```

---

## GL4U amplicon sequencing bootcamps

- [Summer 2023, CSULA](GL4U-CSULA-2023-Amplicon-Sequencing-Bootcamp)

---
