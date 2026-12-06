# Nanopore 病毒檢測自動化 Workflow（Kraken2 分類管線）

一套針對 **Oxford Nanopore 長讀長定序資料** 的自動化病毒檢測流程，透過 `main_3.sh`（或專案中的主控腳本）串聯 `06_Code/` 模組，完成原始讀長品管、長讀長過濾與修剪、清洗後品管、Kraken2 病毒分類，以及版本與樣本路徑清單彙整。

---

## 目錄結構

執行主控腳本時，會依相對路徑自動建立與對齊以下專案目錄：

```text
<專案根目錄>/
├── README.md
├── 01_Data_FASTQ/                        # 放入原始 Nanopore FASTQ / FASTQ.GZ 檔
├── 02_QC/
│   ├── 02-1_raw/                         # 原始讀長 QC 結果
│   └── 02-2_clean/                       # 清洗後讀長 QC 與 chopper 摘要
├── 03_Clean_FASTQ/                       # 過濾修剪後的 *_cleaned.fastq
├── 04_Kraken2_result/                    # Kraken2 分類報告 (*_report.txt)
├── 05_Report/
│   ├── 05-1_All_sample_location/         # 樣本路徑清單紀錄表 (sample_inventory.txt)
│   ├── 05-2_Version_History/             # 管線版本與參數紀錄 (pipeline_version.txt)
│   └── 05-3_Logs/                        # 完整執行日誌 (pipeline_nanopore_*.log)
└── 06_Code/
    ├── config.sh                         # 全域設定檔（參數、執行緒與資料庫路徑）
    ├── check_env.sh                      # 環境與資料庫檢查腳本
    ├── qc_analysis.sh                    # 長讀長品質分析腳本
    ├── clean_data.sh                     # 長讀長過濾與修剪腳本
    └── kraken2.sh                        # Kraken2 病毒分類腳本
