```markdown
# Nanopore 病毒檢測自動化 Workflow（Kraken2 分類管線）

一套針對 **Oxford Nanopore 長讀長定序資料** 的自動化病毒檢測流程，透過 `main_3.sh`（或專案中的主控腳本）串聯 `06_Code/` 模組，完成原始讀長品管、長讀長過濾與修剪、清洗後品管、Kraken2 病毒分類，以及版本與樣本路徑清單彙整[cite: 10]。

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

```



---

## 依賴工具與設定需求

執行前請先確認系統環境具備下列工具與設定：

* **生資工具**：`chopper`、`NanoPlot`、`kraken2`（以及 `qc_analysis.sh`、`clean_data.sh`、`kraken2.sh` 內部呼叫的相關工具）
* **設定檔（`06_Code/config.sh`）**：需定義 `DB_VIRAL`、過濾與修剪參數（`MIN_QUAL`、`MIN_LEN`、`MAX_LEN`、`HEAD_CROP`、`TAIL_CROP`）以及 `THREADS`



---

## 使用方式

1. **放入原始定序檔**
* 將 `.fastq`、`.fastq.gz`、`.fq` 或 `.fq.gz` 檔案放入 `01_Data_FASTQ/`。


2. **確認設定與資料庫**
* 檢查 `06_Code/config.sh` 的 `DB_VIRAL` 路徑、執行緒數與過濾參數是否符合需求。


3. **執行流程**
```bash
bash 06_Code/main_3.sh

```


*(註：請依主控腳本實際存放位置執行；若放在其他路徑，請留意腳本內 `BASE_DIR` 的相對層級推導。)*



---

## 執行步驟說明

1. **環境與資料庫檢查（`check_env.sh`）**：驗證執行環境與病毒資料庫是否就緒；若未通過則中止執行。
2. **版本與參數建檔**：記錄建立時間、定序平台、`chopper` / `NanoPlot` / `kraken2` 版本、過濾參數、資料庫路徑與執行緒數至 `05_Report/05-2_Version_History/pipeline_version.txt`。
3. **樣本清單初始化**：建立 `05_Report/05-1_All_sample_location/sample_inventory.txt` 表格標頭。
4. **逐樣本批次處理（`01_Data_FASTQ/`）**：
* 執行 `qc_analysis.sh` 進行原始讀長 QC（輸出至 `02_QC/02-1_raw`）。
* 執行 `clean_data.sh` 進行過濾與修剪（輸出至 `03_Clean_FASTQ/<樣本>_cleaned.fastq` 與 `02_QC/02-2_clean/<樣本>_chopper_summary.txt`）。
* 再次執行 `qc_analysis.sh` 檢視清洗後讀長 QC（輸出至 `02_QC/02-2_clean`）。
* 執行 `kraken2.sh` 進行病毒分類（輸出至 `04_Kraken2_result/<樣本>_report.txt`）。
* 將樣本資訊與輸出路徑寫入 `sample_inventory.txt`。





---

## 注意事項

* **路徑與目錄一致性**：主控腳本透過 `BASH_SOURCE[0]` 推導專案根目錄，並建立 `01_` 至 `06_` 對應資料夾；跨電腦執行時請維持目錄架構與子腳本完整，並確保 `DB_VIRAL` 與工具路徑在目標機器上可用。
* **上傳 GitHub**：請避免將大型定序原始檔、清洗後讀長、Kraken2 資料庫或龐大執行日誌上傳至 GitHub，建議僅保留程式碼與說明文件。



```

```
