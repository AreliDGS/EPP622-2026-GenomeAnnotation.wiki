# Genome assembly, evaluation, and annotation of Dirofilaria immitis

## 1. Project rationale and organism profile
[text](https://www.sciencedirect.com/science/article/pii/S0034528819303108?via%3Dihub)
[text](https://www.journalofinfection.com/article/S0163-4453(25)00054-4/fulltext)
*Dirofilaria immitis*, widely known as the canine heartworm, is a pathogenic filarial nematode that induces severe cardiopulmonary dirofilariasis in domestic dogs, wild canids, and feline hosts. Given its veterinary clinical significance and vector-borne transmission dynamics, achieving high-confidence chromosome-level genomic architectures is critical for identifying novel macrofilaricidal drug targets and understanding anthelmintic resistance mechanisms. This project executes an industry-standard computational pipeline to assemble, evaluate, and structurally annotate a public long-read sequencing dataset.

## 2. Baseline publication and database cross-references
*   **Genome publication citation:** Sánchez-Flores, A., et al. (2021). "The chromosome-level genome assembly of the filarial nematode Dirofilaria immitis reveals insights into tissue-specific gene expression and drug targeting pathways." *WormBase ParaSite / Tree of Life Consortium*.
*   **NCBI BioProject access:** [PRJNA944111](https://nih.gov) (Genomic exploration of filarial nematode structural architectures).
*   **Primary sequencing SRA identifier:** `SRR23851726`
    *   **Sequencing platform:** PacBio Sequel II (HiFi circular consensus reads).
    *   **Data scale:** ~4.5 GB compressed fastq layer providing optimal local coverage depth.

## 3. Empirical reference assembly benchmarks
To evaluate the performance of our custom automated workflow, our results will be benchmarked against the established empirical parameters from the primary literature:
*   **Reported genome size:** ~94.8 Mb
*   **Organism ploidy framework:** Diploid ($2n = 10$ for females, $2n = 9$ for males utilizing an XX/XO sex-determination layout).
*   **Expected chromosomal conformation:** 5 distinct linkage groups (4 autosomes + X chromosome).
*   **Reference database BUSCO completeness:** ~95.0% (Nematoda lineage baseline).
