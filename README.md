# FanRecentGesture（扇形多工手勢）更新說明

## 參加 Google Play 測試（3 步驟）

1. **加入 Google 測試群組**：https://groups.google.com/g/fanrecentgesture-testers
2. **申請加入封閉測試**：https://play.google.com/apps/testing/com.fanrecent.switcher
3. **前往 Google Play 下載 App**：https://play.google.com/store/apps/details?id=com.fanrecent.switcher

---

## 輔助金鑰 `FRG-Key`（選用）

下載：[Releases](https://github.com/dx9901mk5/FanRecentSwitcher/releases/latest) 內的 `FRG-Key-v*.apk`（持續在此發布）。

`FRG-Key` 讓 Google Play 版主程式透過 [Shizuku](https://shizuku.rikka.app/) 使用進階功能。不裝也能正常使用主程式。

### Shizuku 增強模式
- **加速多工 App 擷取**：直接讀取系統的最近任務與縮圖，已滑掉的 App 不會殘留在扇形列表。
- 提高自由小視窗與左右分割的成功率。
- 一鍵清除時一併清理背景任務。
- 可透過 Shizuku 叫出系統最近任務。

### 啟用方式
1. 安裝並啟動 Shizuku。
2. 安裝 `FRG-Key`，打開「啟用 Shizuku 增強模式」。
3. 開啟主程式 FanRecentGesture，在 Shizuku 授權視窗按「允許」（授權對象是主程式）。

### 沒有 `FRG-Key` 會怎樣？
- 主程式的扇形、手勢、捷徑、懸浮工具等功能照常運作（非 Shizuku 模式）。
- 只有需要 Shizuku 的進階功能會隱藏，包括「負一屏」分頁中的 Shizuku 相關選項。
- 「負一屏」分頁會顯示非 Shizuku 模式提示，說明原因與下載位置。

### 另一項功能：自動移除懸浮視窗提示通知
在 `FRG-Key` 授權「通知存取權」並開啟該開關，即可清除系統的「正在其他應用程式上層顯示」通知。此功能不需要 Shizuku。

---

## 第 5 分頁「負一屏」

在原廠桌面加上覆蓋式 Google 搜尋列（Beta），有三種樣式，可調整透明度、位置與大小。

| 狀態 | 在搜尋列右滑 |
|---|---|
| 沒有 `FRG-Key` | 開啟 Google App |
| 有 `FRG-Key`，並啟用且授權 Shizuku | 可選擇滑出 Google 資訊頁，或開啟 Google App |

- 有金鑰與 Shizuku 時，也可以在桌面首頁左半邊右滑觸發。
- Shizuku 需以無線偵錯或 adb 啟動；以 root 啟動時不支援滑出資訊頁，會改為開啟 Google App。
- 需要另外開啟「負一屏」的無障礙服務，用來判斷是否在桌面首頁；會讀取前景 App 名稱與桌面上的文字，詳見[隱私權政策](docs/privacy.html)。

---

## 更新紀錄

### v3.10.3（2026-12-03）
- 恢復封閉測試期間全功能免費（3.10.0 至 3.10.2 誤帶收費設定）。
- 沒有 `FRG-Key` 時，右滑只開啟 Google App；有金鑰並啟用 Shizuku 後，多出「滑出資訊頁」選項。
- 正式版不再寫入除錯記錄，更新後會清除舊記錄。
- 更正無障礙服務的說明文字。

### v3.10.1
- 版本名稱更正為 3.10.1（版本碼 135），與 Alpha 軌道先前測試的 3.10.0 區分。
- 功能與 3.10.0 相同：第 5 分頁「負一屏」與 FRG-Key 驅動 Shizuku 的設定。

### v3.10.0
- 新增第 5 分頁「負一屏」，整合 Pixel DockSearch 的負一屏資訊頁與覆蓋式搜尋列（Beta）。
- Shizuku 相關功能改為由 `FRG-Key` 驅動：未安裝或未開啟金鑰時，該分頁顯示非 Shizuku 模式提示，其餘功能不受影響。

### v3.9.12（2026-11-29）
- 英文、日文、簡中介面完整翻譯。
- 移除尚未開放的模擬 Dock。
- Pro 改為單一永久授權，不限制裝置台數。
- 修正付款處理中卻顯示購買完成的問題。
- 封閉測試期間全功能免費。

### v3.9.11（2026-11-27）
- 設定中新增「手機下拉快捷鍵」：可將服務開關加入快速設定列（Android 13 以上一鍵加入）。

### v3.9.10（2026-11-26）
- 封閉測試期間免費開放全部 Pro 功能。

### v3.9.9（2026-11-25）
- 長壓 App 圖示可使用扇形捷徑，並可拖曳到桌面。

### v3.9.8（2026-11-24）
- 修正升級視窗的購買與兌換選項沒有顯示的問題。

### v3.9.7（2026-11-24）
- 修正重開機後，透明懸浮桌面的條碼類小工具沒有刷新的問題。

### v3.9.6（2026-11-24）
- 修正備份還原後，透明懸浮桌面的小工具無法顯示的問題。

### v3.9.5（2026-11-23）
- App 名稱支援繁中、簡中、英文、日文。
