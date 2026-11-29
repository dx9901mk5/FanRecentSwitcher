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

### 另一項功能：自動移除懸浮視窗提示通知
在 `FRG-Key` 授權「通知存取權」並開啟該開關，即可清除系統的「正在其他應用程式上層顯示」通知。此功能不需要 Shizuku。

---

## 更新紀錄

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
