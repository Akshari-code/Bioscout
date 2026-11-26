# BioScout: Automated Gene & Mutation Impact Analyzer
**Live Demo** 
[bioscout-x8ccf4zdyvm66dsl66p4q4.streamlit.app](https://bioscout-x8ccf4zdyvm66dsl66p4q4.streamlit.app/)

**BioScout** is an interactive bioinformatics web dashboard built with Python, Biopython, and Streamlit. It allows researchers and students to fetch live coding sequences from NCBI or upload local FASTA files to evaluate sequence composition, simulate point mutations, scan batch variants, discover 6-frame ORFs, and run pairwise sequence alignments.

## Key Features
* **Live NCBI & Local FASTA Ingestion:** Automatically fetches GenBank records via `Bio.Entrez`, extracts Coding Sequences (`CDS`), or parses custom `.fasta` uploads.
* **Nucleotide Metrics & Visualization:** Computes coding length, GC content percentage, and interactive base distribution charts.
* **Single & Batch Mutation Simulator:** Evaluates point mutations (SNPs) and classifies biological consequences into **Silent**, **Missense**, or **Nonsense** shifts—with one-click `.csv` clinical report exports.
* **Regulatory Motif & 6-Frame ORF Discovery:** Searches overlapping DNA motifs (including ambiguous IUPAC codes) and scans all 6 reading frames for candidate protein sequences.
* **Global Pairwise Sequence Alignment:** Aligns query sequences against reference genes to calculate percent identity and visual base-by-base matches.

## Tech Stack
* **Language:** Python 3.x
* **Bioinformatics Engine:** Biopython (`SeqIO`, `Entrez`, `SeqUtils`, `PairwiseAligner`)
* **Data Processing:** Pandas
* **Interactive UI:** Streamlit

## How to Run Locally
1. **Clone the repository:**
   Akshari - [Akshari-code]
   git clone https://github.com
   cd bioscout-hackathon
