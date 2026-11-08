# Genome assembly, evaluation, and annotation of Dirofilaria immitis

## 1. Project rationale and organism profile
[text](https://www.sciencedirect.com/science/article/pii/S0034528819303108?via%3Dihub)
[text](https://www.journalofinfection.com/article/S0163-4453(25)00054-4/fulltext)


# Test 3: Genome Assembly, Evaluation, and Annotation of *Dirofilaria immitis*

This project implements a pipeline to assemble, evaluate, and annotate the genome of the canine heartworm *Dirofilaria immitis* from public PacBio HiFi and Hi-C data.

* **Student:** Areli Daniela González Sandoval
* **Compute Server:** Linux cluster, UTK property. 
* **Test:** 3 (option 4)

---

* * *

## 1. Organism and rationale
*Dirofilaria immitis* is a filarial nematode transmitted by mosquitoes. Adult worms live in the pulmonary arteries and right heart of dogs and other canids, causing cardiopulmonary dirofilariasis (heartworm disease), and the parasite is occasionally zoonotic. Prevention relies almost entirely on macrocyclic lactones, and resistance to these drugs has been reported, which makes a well-annotated, chromosome-scale genome useful for locating resistance-associated variants and candidate drug targets.

* **Ploidy:** diploid
* **Karyotype:** 2n = 10 (Gandasegui et al. 2024)
* **Genome size per haplotype:** ~94 Mb (well below the 300 Mb limit of the exam)

* * *

## 2. Reference publication
**Campos, T. L., Korhonen, P. K., Young, N. D., Sumanam, S. B., Bullard, W., Harrington, J. M., Song, J., Chang, B. C. H., Marhöfer, R. J., Selzer, P. M., & Gasser, R. B. (2025).** Genome-Wide Inference of Essential Genes in *Dirofilaria immitis* Using Machine Learning. *International Journal of Molecular Sciences*, 26(20), 9923. https://doi.org/10.3390/ijms26209923

Supporting reference for karyotype and chromosome structure:
**Gandasegui, J., et al. (2024).** Genome structure and population genomics of the canine heartworm *Dirofilaria immitis*. *International Journal for Parasitology*, 54(2), 89–98. PMID: 37652224.

> **Data provenance note.** The Data Availability statement of Campos et al. (2025) lists BioProject PRJNA1246367, but in NCBI/ENA that accession belongs to *Ancylostoma duodenale* (same lab, University of Melbourne). The *D. immitis* data for this study are in **BioProject PRJNA1245491** (isolate JYD-34), and its assembly **GCA_053925115.1** has exactly the genome size reported in Table 1 of the paper (94,056,743 bp). Verified in ENA on 2026-11-06.

* * *

## 3. Data accessions
| Item | Accession | Platform | Library | Reads | Bases | File size (gz) | Role |
|---|---|---|---|---|---|---|---|
| BioProject | [PRJNA1245491](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA1245491) | – | – | – | – | – | Project (Univ. of Melbourne) |
| BioSample | SAMN47757825 | – | – | – | – | – | Isolate JYD-34, Athens, GA, USA; from dog heart |
| Long reads | [SRR32971245](https://www.ebi.ac.uk/ena/browser/view/SRR32971245) | PacBio Sequel IIe | WGS, HiFi (CCS) | 772,280 | 6,814,523,386 | 3.8 GB | Contig assembly |
| Hi-C | [SRR32971244](https://www.ebi.ac.uk/ena/browser/view/SRR32971244) | Illumina NextSeq 2000 | Hi-C, paired-end | 201,265,978 pairs | 60,379,793,400 | 15.8 + 15.7 GB | Haplotype phasing |
| Published assembly | [GCA_053925115.1](https://www.ncbi.nlm.nih.gov/datasets/genome/GCA_053925115.1/) | – | – | – | 94,056,743 | – | Comparison baseline |

Expected HiFi coverage: 6,814,523,386 bp / 94,056,743 bp ≈ **72× total (~36× per haplotype)**.

* * *

## 4. Published genome statistics (comparison targets)
Values from Campos et al. (2025), Table 1, unless stated otherwise.

| Metric | Published value |
|---|---|
| Assembly size | 94,056,743 bp |
| Number of scaffolds | 84 |
| Scaffold N50 (L50) | 15,667,105 bp (3) |
| Chromosome-scale scaffolds | 5 (X + autosomes I–IV) |
| GC content | 27.8% |
| Repeat content | 9.7% |
| Ploidy / heterozygosity | Diploid; ~0.6% |
| Specimen | Single male worm |
| BUSCO completeness | 93.6% complete (94.4% complete + fragmented) |
| Protein-coding genes | 11,852 (14,247 transcripts/isoforms) |
| Mean gene length | 4,447 bp |
| Mean exons per gene | 9.4 |
| Assembly approach in paper | FALCON-Phase contigs + Phase Genomics Proximo Hi-C scaffolding |

* * *

## 5. Pipeline overview
The workflow follows the class *Genome Assembly* and *Genome Annotation* modules (EPP622 2026), adapted to a diploid nematode.

The two read types are processed **independently** until the assembly step: the PacBio HiFi reads build the assembly graph, and the Hi-C read pairs are only used by hifiasm to assign heterozygous regions to haplotype 1 or haplotype 2.

```mermaid
flowchart TD
    A["PacBio HiFi reads<br/>SRR32971245"] --> B["fastplong<br/>(Step 1)"]
    C["Hi-C reads R1 + R2<br/>SRR32971244"] --> D["fastp<br/>(Step 1)"]
    B --> E["hifiasm Hi-C mode<br/>(Step 2)"]
    D --> E
    E --> F["hap1 contigs"]
    E --> G["hap2 contigs"]
    F --> H["bbmap + compleasm nucleotide<br/>(Steps 3-4)"]
    G --> H
    F --> I["Helixer gene models<br/>(Step 5)"]
    I --> J["gffread + compleasm protein<br/>(Step 6)"]
    I --> K["AGAT statistics<br/>(Step 7)"]
    H --> L["Nucleotide vs protein table<br/>(Step 7)"]
    J --> L
```

| Step | Wiki page | Tool (version) | Conda env | Script | Main output |
|---|---|---|---|---|---|
| 0 | [[0. Environment Setup and Data Download]] | wget, md5sum, apptainer | annotation | `00_download_data.sh` | `raw_data/*.fastq.gz`, `reference/*.fna` |
| 1 | [[1. Read Trimming (fastplong and fastp)]] | fastplong (v0.7.1), fastp | assembly | `01_fastplong.sh`, `01_fastp_hic.sh` | `results/01_fastplong/`, `results/01_fastp_hic/` |
| 2 | [[2. Genome Assembly (hifiasm Hi-C mode)]] | hifiasm (v0.25.0), gfatools | assembly | `02_hifiasm.sh` | `results/02_assembly/*.hic.hap{1,2}.p_ctg.fasta` |
| 3 | [[3. Contiguity Statistics (bbmap)]] | bbmap stats.sh (v40.05) | assembly | `03_bbmap_stats.sh` | `results/03_bbmap_stats/*.stats.txt` |
| 4 | [[4. Assembly Completeness (compleasm nucleotide)]] | compleasm (v0.2.10), nematoda_odb12 | compleasm | `04_compleasm_nt.sh` | `results/04_compleasm_nt/*.COMPLEASM/summary.txt` |
| 5 | [[5. Gene Annotation (Helixer)]] | Helixer (v0.3.2, Apptainer, GPU) | annotation | `05_helixer.sh` | `results/05_helixer/*.hap1.p_ctg.gff3` |
| 6 | [[6. Protein Completeness (compleasm protein)]] | gffread (v0.12.9), compleasm (v0.2.10) | annotation, compleasm | `06_compleasm_protein.sh` | `results/06_compleasm_protein/*.PROTEINS.COMPLEASM/summary.txt` |
| 7 | [[7. Results Summary and Comparison]] | AGAT (agat_sp_statistics.pl), awk | agat | `07_agat_summary.sh` | `results/07_summary/*.md` |
| 8 | [[8. Reflection]] | – | – | – | – |

* * *

## 6. Project directory structure
```
/lustre/isaac24/proj/UTK0505/agonza84/EPP622-2026-GenomeAnnotation/
├── raw_data/                 # SRR32971245 (HiFi), SRR32971244_1/2 (Hi-C)
├── reference/                # published assembly GCA_053925115.1
├── databases/compleasm_mb/   # BUSCO nematoda_odb12 lineage for compleasm
├── containers/               # Helixer Apptainer image (.sif)
├── scripts/                  # 00–07 Slurm scripts
├── logs/                     # Slurm .out/.err files and software versions
└── results/
    ├── 01_fastplong/
    ├── 01_fastp_hic/
    ├── 02_assembly/
    ├── 03_bbmap_stats/
    ├── 04_compleasm_nt/
    ├── 05_helixer/
    ├── 06_compleasm_protein/
    └── 07_summary/
```

* * *

## 7. Computing environment
* **Cluster:** ISAAC (UTK), Lustre project space `/lustre/isaac24/proj/UTK0505/agonza84/`
* **Scheduler:** Slurm; account `ISAAC-UTK0505`; partition/QOS `short` (CPU jobs) and `campus-gpu` (Helixer, NVIDIA V100S)
* **Conda environments** (activated with `eval "$(conda shell.bash hook)"` + `conda activate`, as in class):
  * `assembly`: fastplong, fastp, bgzip, hifiasm, gfatools, bbmap
  * `annotation`: gffread, apptainer
  * `compleasm`: compleasm (separate environment, as in class)
  * `agat`: AGAT (installed separately, as recommended in class)
* **Container:** `helixer_v0.3.2_cuda_11.8.0-cudnn8.sif` from `quay.io/biocontainers/helixer-docker`
* Exact versions were recorded in `logs/software_versions.txt` (see Step 0).

* * *

