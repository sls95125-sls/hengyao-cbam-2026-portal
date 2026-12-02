# 系統架構與稽核資料規格文件 (Architecture & Data Schema)

## 1. 系統分層架構

本平台採用 **零後端依賴、純前端計算與文件引擎 (Zero-Backend Client-Side Architecture)** 設計，確保企業內部盤查機敏數據無須上傳外部伺服器即可完成試算與稽核檔案產出，並可同時部署於 **GitHub Pages** 與 **Google Drive 離線本機瀏覽**。

```mermaid
flowchart TD
    UI["集團切換與五大合規視圖 (index.html)"] --> Engine["CBAM 雙軌計算引擎 computeMetrics()"]
    Data["2025 範本資料層 (group_companies_2025.json) + 歐盟法規表 (eu_regulations_2026.json)"] --> Engine
    Engine --> Viz["視覺化層: 2026-2028 SVG 對比圖 / 碳排拆解條 / MP-MMD-溝通模板視圖"]
    Engine --> Export["稽核檔案匯出層: SpreadsheetML (.xls) / Word (.doc) / CSV / JSON"]
```

---

## 2. 核心計算公式 (Calculation Engine)

### 2.1 實際值路徑 (Actual Values — Column A)
- **前驅物損耗比**：`m_i = Q_precursor,in / Q_prod`
- **成品特定直接隱含碳排**：
  `SEE_direct,actual = (DirEm_plant / Q_prod) + Σ(m_i × SEE_direct,precursor_i)`
- **成品特定間接隱含碳排**：
  `SEE_indirect,actual = ((Electricity_MWh × EF_grid) / Q_prod) + Σ(m_i × SEE_indirect,precursor_i)`
- **Column A 加權標竿值**：
  `BM_weighted = 0.038 + (m_primary × 1.364)`
- **實測免費配額扣減**：
  `SEFA_actual,y = CBAM_y × CSCF_y × BM_weighted`
- **淨應課稅碳排強度**：
  `Net_Taxable_Actual = max(0, SEE_direct,actual - SEFA_actual,y)`

### 2.2 歐盟官方預設值路徑 (Default Values — Column B)
- **加成後毛預設強度**：`SEE_DV,y = DV_base(Country, CN) × (1 + Markup_y)`
- **預設免費配額扣減**：`SEFA_DV,y = CBAM_y × CSCF_y × 1.364`
- **淨應課稅碳排強度**：`Net_Taxable_DV = max(0, SEE_DV,y - SEFA_DV,y)`

---

## 3. 稽核檔案匯出規格

| 匯出函式 | 檔案格式 | 包含內容與工作表 |
| :--- | :--- | :--- |
| `downloadMPWorkbook()` | SpreadsheetML (`.xls`) | `A_INSTALLATION`, `B_CBAM_GOODS`, `C_PROCESS_MAP`, `D_E_SOURCES_DATA`, `F_G_PRECURSORS_MASS`, `J_A5_COMPLIANCE`, `K_VERIFIER_READINESS` |
| `downloadCommTemplateWorkbook()` | SpreadsheetML (`.xls`) | `Summary_Communication`, `Summary_Products`, `C_Emissions_and_Energy`, `D_Processes`, `E_PurchPrec`, `EFDA_Field_Mapping`, `Financial_2026_2028` |
| `downloadAuditDoc('mp' \| 'mmd')` | Word HTML (`.doc`) | 雙語五章節報告、法源引用表、稽核疑慮揭露表、四眼原則簽核欄 |
| `downloadSummaryCSV()` | UTF-8 BOM (`.csv`) | 各 CN Code 實際值 vs 預設值與節省金額明細 |
| `downloadJSONConfig()` | `.json` | 完整集團設定與參數快照（供 `importJSONConfig()` 跨年度增修載入） |

---

## 4. 2025 範本基準數值校驗

| 公司與口徑 | 成品產量 (t) | 損耗比 `m_i` | `SEE_direct` | `SEE_indirect` | 2026 `Net Actual` | 2026 `Net DV` (TW/CN) |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: |
| **恒耀工業 (MMD 擴大邊界)** | 32,826 | 1.1669 | 2.3533 | 0.9551 | 0.7644 | 1.6478 (TW) |
| **恒耀工業 (EFDA 口徑)** | 41,512.06 | 1.0780 | 2.0780 | 1.1148 | 0.6073 | 1.6478 (TW) |
| **恒耀國際 (2025 Q4 模板)** | 14,738 | 1.1211 | 2.500048 | 1.123067 | 0.9720 | 1.6478 (TW) |
| **廈門同恒 (2026 示範)** | 15,488 | 1.1299 | 2.4364 | 1.2340 | 0.8967 | 5.6826 (CN) |
