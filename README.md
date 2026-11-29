# 《無盡的未來》（Hatsumira -from the future undying-）繁體中文漢化補丁

本專案為 Frontwing 作品 **《果つることなき未来ヨリ》（Hatsumira -from the future undying-）Steam 日文原版（已安裝[官方補丁](http://en.frontwing.jp/download/hatsumira/jp/) / `update00.int`）**之**繁體中文（zh-TW）**非官方漢化補丁，涵蓋完整劇情腳本、介面腳本、角色名稱表，以及 Windows 視窗選單與設定介面中文化。

> **適用版本**：本補丁以**日文原版安裝檔案並已套用[官方補丁](http://en.frontwing.jp/download/hatsumira/jp/)）**為基礎製作；請確認遊戲目錄內已有官方補丁後再覆蓋本漢化檔案。

---

## ✨ 漢化內容與特色

- **完整劇情與系統腳本翻譯**：共 42,842 筆文本（221 個 `.cst` 劇情腳本、5 個 `.fes` 介面腳本、`nametable.csv`、`startup.xml`），經 `OpenCC (s2twp)` 台灣繁體用語與字形校對，無殘留日文假名或簡體字。
- **原生 Unicode 字型渲染 (`version.dll` + `cp932_remap.bin`)**：透過代理 DLL 將 CP932 缺字之 417 個繁體中文字元映射並以 `Noto Sans TC`（思源黑體繁體中文）Unicode 繪製，無缺字、無重疊。
- **視窗與設定介面繁體中文化**：視窗標題、上方選單列（系統／顯示／設定／說明）、離開確認視窗、遊戲環境設定與系統環境設定表格皆已轉為繁體中文。
- **修正繁中 Windows 無法存檔與無法正常關閉問題**：將存檔路徑調整為純英文 `%USERPROFILE%\Frontwing\Hatsumira`，確保在繁體中文系統環境下可正常存檔與讀檔，並一併解決原本因存檔失敗導致遊戲結束時無法正常關閉的問題。
- **非破壞性封裝**：不修改遊戲原始 `.int` 封包，隨時可完整還原日文原版。

---

## 📦 檔案說明

| 檔案／資料夾 | 說明 |
| --- | --- |
| `update01.int` | 繁體中文封包（劇情 `.cst`、介面 `.fes`、角色名表 `nametable.csv`、`startup.xml`） |
| `version.dll` | 32 位元代理 DLL（Unicode 字型渲染、選單與設定視窗中文化） |
| `cp932_remap.bin` | 繁體中文字元雙位元組映射表 |
| `config/startup.xml` | 更新視窗標題與存檔路徑設定 |
| `還原用備份/config/startup.xml` | 原始日文版 `startup.xml` 備份 |
| `安裝與還原說明.md` | 詳細安裝、存檔備份與還原步驟 |

---

## 🚀 安裝方法

1. 下載本倉庫所有檔案（可點右上角 **Code → Download ZIP** 並解壓縮）。
2. （建議）確認電腦已安裝 **Noto Sans TC**（思源黑體繁體中文）字型。
3. 將以下檔案與資料夾複製並覆蓋至 Steam 遊戲主目錄（`Hatsumira.exe` 所在位置，預設為 `...\Steam\steamapps\common\Hatsumira -from the future undying-`）：
   - `update01.int`
   - `version.dll`
   - `cp932_remap.bin`
   - `config/startup.xml`（覆蓋原檔）
4. 從 Steam 啟動遊戲即可遊玩！

> **提示**：首次啟動時若跳出畫面模式選擇視窗，左邊按鈕為「全螢幕」、右邊按鈕為「視窗模式」。

---

## 💾 存檔位置

存檔位於以下資料夾（更換電腦時請記得一併備份）：

```text
%USERPROFILE%\Frontwing\Hatsumira
```

---

## 🔄 還原日文原版

1. 刪除遊戲資料夾內的 `update01.int`、`version.dll`、`cp932_remap.bin`。
2. 將 `還原用備份/config/startup.xml` 覆蓋回遊戲的 `config/startup.xml`（或透過 Steam 驗證遊戲檔案完整性）。

---

## ⚠️ 注意事項

- **遊戲無法正常關閉問題說明**：原版在繁體中文 Windows 環境下，除了會發生無法存檔的問題外，結束遊戲時也會連帶發生無法正常關閉的情況；套用本補丁並修正存檔路徑（`config/startup.xml`）解決存檔問題後，遊戲關閉即可恢復正常。
- 遊戲內部分預先繪製的 `.hg3` 圖片按鈕（如標題畫面的 `はじめから / つづきから / 環境設定 / インフォメーション / ゲーム終了`）保留原版美術貼圖，由上至下依序為：**從頭開始、繼續遊戲、環境設定、資訊、結束遊戲**。
- 本補丁僅供學習與交流使用，遊戲本體版權歸 Frontwing 所有，請支持正版遊戲。

---

## 🛠️ 翻譯與製作流程

本補丁由 **Gemini 4 Hydrogen** 協助架構分析、腳本解包／封裝與代理程式開發，並搭配本地端 AI 模型 **Qwen3.8-Flash-Next（Strata）** 執行批次翻譯流程：

1. **封包解析與文本提取**：解析 CatSystem2 `KIF` 加密封包與 `.cst` / `.fes` 腳本，提取全數 42,842 筆不重複劇情、角色名稱、選項與介面文字並建立專有名詞對照表。
2. **AI 批次翻譯**：以 **Gemini 4 Hydrogen** 協作設計翻譯管線與結構防錯機制，驅動本地端 **Qwen3.8-Flash-Next** 進行多輪批次翻譯。
3. **品質檢查與台灣繁中校對**：透過 `OpenCC (s2twp)` 與自動化腳本過濾簡體字、日文假名殘留、控制碼與 `Noto Sans TC` 字型缺字檢查。
4. **Unicode 渲染與系統介面中文化**：編譯 `version.dll` 代理程式搭配 `cp932_remap.bin`，解決繁體中文 Windows 下的字碼渲染、視窗選單／設定介面亂碼與存檔路徑相容問題。
