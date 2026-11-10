# Test 3: Genome Assembly, Evaluation, and Annotation of *Dirofilaria immitis*

This project implements a pipeline to assemble, evaluate, and annotate the genome of the canine heartworm *Dirofilaria immitis* from public PacBio HiFi and Hi-C data.

* **Student:** Areli Daniela González Sandoval
* **Test:** 3 (option 4)

---

## 1. Organism and rationale
*Dirofilaria immitis* is a filarial nematode transmitted by mosquitoes. Adult worms resides in the pulmonary arteries and right heart of many domestic animals, especially dogs and cats, causing cardiopulmonary dirofilariasis (heartworm disease), and produce blood circulating microfilarie in dogs (Figure 1). Prevention relies almost entirely on macrocyclic lactones, and resistance to these drugs has been reported, which makes a well-annotated, chromosome-scale genome useful for locating resistance-associated variants and candidate drug targets (Anvari et al., 2020; Gandasegui et al. 2024).
<img width="3160" height="1969" alt="gr1" src="https://github.com/user-attachments/assets/ae6a7b79-2b07-44b8-914e-5128d542cb41" />

* **Ploidy:** diploid
* **Karyotype:** 2n = 10 (Gandasegui et al. 2024)
* **Genome size per haplotype:** ~94 Mb

![Life cycle of Dirofilaria immitis](<img width="3160" height="1969" alt="gr1" src="https://github.com/user-attachments/assets/3014ff50-af7b-458e-9c92-98d267061931" />)

**Figure 1.** Life cycle of *Dirofilaria immitis*.

![alt](url)
---

## 2. Reference publication
**Campos, T. L., Korhonen, P. K., Young, N. D., Sumanam, S. B., Bullard, W., Harrington, J. M., Song, J., Chang, B. C. H., Marhöfer, R. J., Selzer, P. M., & Gasser, R. B. (2025).** Genome-Wide Inference of Essential Genes in *Dirofilaria immitis* Using Machine Learning. *International Journal of Molecular Sciences*, 26(20), 9923. https://doi.org/10.3390/ijms26209923

**Gandasegui, J., et al. (2024).** Genome structure and population genomics of the canine heartworm *Dirofilaria immitis*. *International Journal for Parasitology*, 54(2), 89–98. PMID: 37652224.

> **Data provenance:** The *D. immitis* data for this study are in **BioProject PRJNA1245491** (isolate JYD-34), and its assembly **GCA_053925115.1**.  Table 1 summarizes the published genome metrics (Campos et al., 2025), matching the assembly size (94,056,743 bp) verified in ENA on 2026-11-06. The GenBank WGS record of this assembly (JBNNEG000000000.1; isolate JYD-34, BioProject PRJNA1245491, BioSample SAMN47757825; submitted by P. K. Korhonen and T. L. Campos, University of Melbourne) reports 72x PacBio coverage, which matches the coverage calculated here from SRR32971245 (6,814,523,386 bp / 94,056,743 bp = 72.5x), indicating that the downloaded HiFi run is the data behind the published assembly. A complete summary of all sequencing runs, reference assemblies, and database accessions used in this study is provided in Table 2.

--- 

## Table 1. Published genome statistics (Campos et al., 2025)

| Metric | Published value |
|---|---|
| Assembly size | 94,056,743 bp |
| Number of scaffolds | 84 |
| Scaffold N50 (L50) | 15,667,105 bp (3) |
| Chromosome-scale scaffolds | 5 (autosomes I–IV + X) |
| GC content | 27.8% |
| Repeat content | 9.7% |
| Ploidy / heterozygosity | Diploid; ~0.6% |
| Specimen | Single male worm |
| BUSCO completeness | 93.6% complete (94.4% complete + fragmented) |
| Protein-coding genes | 11,852 (14,247 transcripts/isoforms) |
| Mean gene length | 4,447 bp |
| Mean exons per gene | 9.4 |
| Assembly method (paper, Section 4.2) | FALCON-Phase contigs and phasing → Hi-C scaffolding with the Phase Genomics Proximo platform (~20,000 runs) → manual curation in Juicebox → second FALCON-Phase run at scaffold level |
| Assembly metadata (GenBank [JBNNEG000000000.1](https://www.ncbi.nlm.nih.gov/nuccore/JBNNEG000000000.1)) | "Canu v2.2", 72x PacBio, assembly date 2022 (assembler name disagrees with the paper; sequence names such as `000000F_1___fragment_10___debris` match the FALCON-Phase + Juicebox workflow described in the paper) |
| Hi-C library (paper) | Proximo Hi-C 4.0 kit; restriction enzymes DpnII, DdeI, HinfI and MseI; Illumina NovaSeq, >302 M read pairs per sample |
| Repeats (paper) | 9.7%, RepeatModeler v2.0.4 + RepeatMasker v4.1.5 |
| Gene prediction (paper) | BRAKER3 with RNA-seq evidence; BUSCO v5.1.2 |
| Genome size estimate (paper, GenomeScope, k = 21) | ~80.3 Mb; heterozygosity 0.537%; k-mer coverage ~29.7x |

### Published chromosomes (from the reference FASTA; names from the paper, Figure 3)
```bash
cd /lustre/isaac24/proj/UTK0505/agonza84/EPP622-2026-GenomeAnnotation/reference
grep -c ">" dirofilaria_reference_GCA_053925115.1.fna                              # 84 sequences
grep ">" dirofilaria_reference_GCA_053925115.1.fna | grep -c "chromosome"          # 5 chromosomes
grep ">" dirofilaria_reference_GCA_053925115.1.fna | grep -c "debris"              # 59 unplaced "debris" pieces
awk '/^>/{if(name) print name"\t"len; name=$1" "$7; len=0; next} {len+=length($0)} END{print name"\t"len}' \
  dirofilaria_reference_GCA_053925115.1.fna | head -n 5                            # chromosome lengths
```

| GenBank accession | Chromosome | Paper scaffold name | Length (bp) |
|---|---|---|---|
| CM132908.1 | I | PGA_scaffold2 (19 contigs) | 17,113,741 |
| CM132909.1 | II | PGA_scaffold4 (18 contigs) | 15,025,590 |
| CM132910.1 | III | PGA_scaffold3 (11 contigs) | 15,667,105 |
| CM132911.1 | IV | PGA_scaffold5 (7 contigs) | 15,145,155 |
| CM132912.1 | **X** | PGA_scaffold1 (18 contigs) | 27,526,700 |

The five chromosomes total 90,478,291 bp (96.2% of the assembly). The X is the largest chromosome, and the paper reports structural differences in the X compared with a previously published assembly.


## Table 2. Data accesions
| Item | Accession | Platform | Library | Reads | Bases | File size (gz) | Role |
|---|---|---|---|---|---|---|---|
| BioProject | [PRJNA1245491](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA1245491) | – | – | – | – | – | Project (Univ. of Melbourne) |
| BioSample | SAMN47757825 | – | – | – | – | – | Isolate JYD-34, Athens, GA, USA; from dog heart |
| Long reads | [SRR32971245](https://www.ebi.ac.uk/ena/browser/view/SRR32971245) | PacBio Sequel IIe | WGS, HiFi (CCS) | 772,280 | 6,814,523,386 | 3.8 GB | Contig assembly |
| Hi-C | [SRR32971244](https://www.ebi.ac.uk/ena/browser/view/SRR32971244) | Illumina NextSeq 2000 | Hi-C, paired-end | 201,265,978 pairs | 60,379,793,400 | 15.8 + 15.7 GB | Haplotype phasing |
| Published assembly | [GCA_053925115.1](https://www.ncbi.nlm.nih.gov/datasets/genome/GCA_053925115.1/) | – | – | – | 94,056,743 | – | Comparison baseline |
| WGS project (GenBank) | [JBNNEG000000000.1](https://www.ncbi.nlm.nih.gov/nuccore/JBNNEG000000000.1) | PacBio | – | 84 sequences | – | – | Sequences JBNNEG010000001–084; chromosomes CM132908–CM132912 |

---

## 3. Pipeline overview

| Step | Wiki page | Tool (version) | Conda env | Script | Main output |
|---|---|---|---|---|---|
| 0 | [[0. Environment Setup and Data Download]] | wget, md5sum, compleasm download, apptainer (v1.5.4) | – (`dtn1`), annotation, compleasm | `00_download_data.sh`, `00b_prepare_databases.sh` | `/lustre/isaac24/proj/UTK0505/agonza84/EPP622-2026-GenomeAnnotation/raw_data/`, `/lustre/isaac24/proj/UTK0505/agonza84/EPP622-2026-GenomeAnnotation/reference/`, `/lustre/isaac24/proj/UTK0505/agonza84/EPP622-2026-GenomeAnnotation/databases/compleasm_mb/`, `/lustre/isaac24/proj/UTK0505/agonza84/EPP622-2026-GenomeAnnotation/containers/` |
| 1 | [[1. Read Trimming (fastplong and fastp)]] | fastplong (v0.7.1), fastp (v1.4.0), MultiQC (v1.35) | assembly, snps | `01_fastplong.sh`, `01_fastp_hic.sh` | `/lustre/isaac24/proj/UTK0505/agonza84/EPP622-2026-GenomeAnnotation/results/01_fastplong/`, `/lustre/isaac24/proj/UTK0505/agonza84/EPP622-2026-GenomeAnnotation/results/01_fastp_hic/`, `/lustre/isaac24/proj/UTK0505/agonza84/EPP622-2026-GenomeAnnotation/results/01_multiqc/` |
| 2 | [[2. Genome Assembly (hifiasm Hi-C mode)]] | hifiasm (v0.25.0), gfatools (v0.4-r214) | assembly | `02_hifiasm.sh` | `/lustre/isaac24/proj/UTK0505/agonza84/EPP622-2026-GenomeAnnotation/results/02_assembly/dirofilaria_hic_asm.hic.hap{1,2}.p_ctg.fasta` |
| 3 | [[3. Contiguity Statistics (bbmap)]] | bbmap stats.sh (v40.05) | assembly | `03_bbmap_stats.sh` | `/lustre/isaac24/proj/UTK0505/agonza84/EPP622-2026-GenomeAnnotation/results/03_bbmap_stats/` |
| 4 | [[4. Assembly Completeness (compleasm nucleotide)]] | compleasm (v0.2.10), nematoda_odb12 | co

---

## 4. Project directory structure
```
/lustre/isaac24/proj/UTK0505/agonza84/EPP622-2026-GenomeAnnotation/
├── raw_data/                 # SRR32971245 (HiFi), SRR32971244_1/2 (Hi-C)
├── reference/                # published assembly GCA_053925115.1
├── databases/compleasm_mb/   # BUSCO nematoda_odb12 lineage for compleasm
├── containers/               # Helixer Apptainer image (.sif)
├── scripts/                  # 00–07 Code
├── logs/                     # Slurm .out/.err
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

---

## 5. Computing environment
* **Cluster:** Linux cluster, UTK property
* **Conda environments** (previously created on Lab sessions during Module 3):
  * `assembly`: fastplong, fastp, bgzip, hifiasm, gfatools, bbmap
  * `annotation`: gffread, apptainer
  * `compleasm`: compleasm
  * `agat`: AGAT 
* **Container:** `helixer_v0.3.2_cuda_11.8.0-cudnn8.sif` from `quay.io/biocontainers/helixer-docker`

---
