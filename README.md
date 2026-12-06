# kraken2_identify_for_nanopore_viral_database
這段 main_3.sh 是另一套以 Kraken2 病毒分類為主軸的 Oxford Nanopore 長讀長自動化流程主控腳本，核心任務是完成「原始 QC → 讀長過濾/修剪 → 清洗後 QC → Kraken2 病毒分類」並彙整樣本清單與版本紀錄。
