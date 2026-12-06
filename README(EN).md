```markdown
# Nanopore Viral Detection Workflow (Kraken2 Classification Pipeline)

An automated bioinformatics workflow for **Oxford Nanopore long-read sequencing data** focused on viral detection. Driven by the master script and modular scripts under `06_Code/`, it performs raw read QC, long-read filtering and trimming, post-cleaning QC, Kraken2 viral classification, and version/sample inventory logging.

---

## Directory Structure

When executed, the pipeline creates and aligns the following project directories relative to the project root:

```text
<project_root>/
├── README(EN).md
├── 01_Data_FASTQ/                        # Input raw Nanopore FASTQ / FASTQ.GZ files
├── 02_QC/
│   ├── 02-1_raw/                         # Raw read QC outputs
│   └── 02-2_clean/                       # Cleaned read QC and chopper summary outputs
├── 03_Clean_FASTQ/                       # Filtered and trimmed *_cleaned.fastq files
├── 04_Kraken2_result/                    # Kraken2 classification reports (*_report.txt)
├── 05_Report/
│   ├── 05-1_All_sample_location/         # Sample path inventory (sample_inventory.txt)
│   ├── 05-2_Version_History/             # Pipeline version and parameter log (pipeline_version.txt)
│   └── 05-3_Logs/                        # Full run logs (pipeline_nanopore_*.log)
└── 06_Code/
    ├── config.sh                         # Centralized configuration (parameters, threads, DB path)
    ├── check_env.sh                      # Environment and database preflight check script
    ├── qc_analysis.sh                    # Long-read QC script
    ├── clean_data.sh                     # Long-read filtering and trimming script
    ├── kraken2.sh                        # Kraken2 viral classification script
    └── main.sh

```

---

## Dependencies & Configuration

Before running the workflow, ensure the following tools and settings are configured:

* **Bioinformatics tools**: `chopper`, `NanoPlot`, `kraken2` (plus any dependencies invoked inside `qc_analysis.sh`, `clean_data.sh`, and `kraken2.sh`)
* **Configuration (`06_Code/config.sh`)**: Defines `DB_VIRAL`, filtering/trimming parameters (`MIN_QUAL`, `MIN_LEN`, `MAX_LEN`, `HEAD_CROP`, `TAIL_CROP`), and `THREADS`



---

## Quick Start

1. **Place Input Files**
* Put `.fastq`, `.fastq.gz`, `.fq`, or `.fq.gz` files into `01_Data_FASTQ/`


2. **Verify Configuration & Database**
* Check `06_Code/config.sh` for `DB_VIRAL`, thread count, and filtering/trimming thresholds


3. **Run the Workflow**
```bash
bash 06_Code/main.sh

```


*(Adjust the invocation path if your master script is stored elsewhere, and keep `BASE_DIR` relative path resolution in mind.)*



---

## Workflow Steps

1. **Environment & Database Check (`check_env.sh`)**: Verifies runtime environment and viral database readiness; exits if checks fail.
2. **Version & Parameter Logging**: Records timestamp, sequencing platform, `chopper` / `NanoPlot` / `kraken2` versions, filtering parameters, database path, and thread count to `05_Report/05-2_Version_History/pipeline_version.txt`.
3. **Sample Inventory Initialization**: Creates the table header in `05_Report/05-1_All_sample_location/sample_inventory.txt`.
4. **Per-Sample Batch Processing (`01_Data_FASTQ/`)**:
* Runs `qc_analysis.sh` on raw reads (outputs to `02_QC/02-1_raw`)
* Runs `clean_data.sh` for filtering and trimming (outputs `03_Clean_FASTQ/<sample>_cleaned.fastq` and `02_QC/02-2_clean/<sample>_chopper_summary.txt`)
* Runs `qc_analysis.sh` on cleaned reads (outputs to `02_QC/02-2_clean`)
* Runs `kraken2.sh` for viral classification (outputs `04_Kraken2_result/<sample>_report.txt`)
* Appends sample metadata and output paths to `sample_inventory.txt`



```
