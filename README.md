# 合理調整宣導討論平台 v5.3｜261204 工作坊連線修復版

**網站：** https://madspider02.github.io/261204-ra-platform/
**講師後台：** https://madspider02.github.io/261204-ra-platform/#admin

**資料後台（保留使用者新網址）：**
https://script.google.com/macros/s/AKfycbwDsv1i_KFLBrtaCZYHwF11384c-70xn4Ng7PJulv9PkfAHWAD1G5NNFV5OklL94_hhdQ/exec

## 這次修了什麼？

1. **移除啟動時等待 Apps Script 才顯示登入／後台的阻塞問題。** 即使 Apps Script 目前無法連線，教師姓名輸入框和 `#admin` 講師密碼框都會立即出現。
2. 網頁頂部新增「後台連線狀態／重新檢查」。會分辨正常、版本不一致、缺少 `setup()`、講師密碼未設定、網路或公開權限問題，不再靜默忽略後台錯誤。
3. **Code.gs 提供可直接開啟的安全健康檢查**，不會洩漏密碼或參與者回應；檢查 `?action=ping` 會回覆 `version:5, apiRevision:"5.3", openThrough, adminConfigured`。
4. 保留原本 Google Apps Script 網址，仍使用 `RA5_` 開頭的八張工作表；不刪除既有資料。
5. 將此新 GitHub 儲存庫的暱稱、草稿儲存鍵與舊的 `/ra-platform/` 分開，避免同一個 `github.io` 網域的不同工作坊混用瀏覽器本機草稿。以前已提交至 Google Sheets 的答案仍可使用原暱稱重新載入。
6. 原有四個區塊、主責單位、四項原則、投票結果、問答和個人 PDF 功能不變。

## 更新步驟（須更新兩端）

**先備份**目前 GitHub `index.html`、Apps Script `Code.gs`，以及 Google Sheets。

1. 打開你這個部署網址所對應的 **Google Apps Script 專案**，以新版 `Code.gs` 覆蓋原程式並儲存。重要：要更新**實際部署該 `/exec` 的專案**，不是不同的舊專案。
2. 在 Apps Script 上方選 `setup` → **執行**。程式會檢查或新增 8 張 `RA5_` 表，不會刪除已提交的資料。若你使用獨立專案、非試算表綁定專案，請在指令碼屬性另外設定 `RA5_SHEET_ID`（Google Sheets URL `/d/` 後的試算表 ID）。
3. 前往「專案設定（齒輪）→ 指令碼屬性」，確認 `RA5_ADMIN_PASSWORD` **確實存在而且至少 12 字**，這就是講師登入要輸入的密碼。請勿放進 GitHub，也不必告訴我。
4. **部署 → 管理部署作業 → 鉛筆編輯**：執行身分選 **我**、存取權選 **所有人**，版本選 **新版本**，儲存並重新部署。不要只按「儲存程式」而忘記部署；若是更新同一個部署，`/exec` URL 通常不變。
5. 打開以下健康檢查網址：

   https://script.google.com/macros/s/AKfycbwDsv1i_KFLBrtaCZYHwF11384c-70xn4Ng7PJulv9PkfAHWAD1G5NNFV5OklL94_hhdQ/exec?action=ping

   **正常時**應看到大致如下的 JSON（`openThrough` 數字依開放進度不同）：

   ```json
   {"ok":true,"version":5,"apiRevision":"5.3","openThrough":1,"adminConfigured":true}
   ```

6. 在 GitHub 儲存庫 `madspider02/261204-ra-platform` 的**發布來源根目錄**，以新版 `index.html` 覆蓋原檔並 Commit。確認 GitHub **Settings → Pages** 發布分支／資料夾正確；如果 Pages 使用 `main` 根目錄，請把 `index.html` 放在 `main` 根目錄。
7. 用**無痕視窗**先開教師頁，輸入「測試老師」；再用另一個分頁開講師後台，以自訂講師密碼登入、按「開放區塊 2」。成功後，在教師端重新整理，確認第二區塊開放。請再提交一筆測試答案，確認 Google Sheets 有新資料。

## 健康檢查錯誤如何解讀？

| 看到的結果 | 可能原因與處理 |
|---|---|
| Google 登入畫面／無權存取／403 | Apps Script 發布權限不是「所有人」，或開錯部署網址；使用無痕視窗確認 |
| `請從活動網頁操作` | 仍是舊版 `Code.gs`；部署新版 v5.3 後再測試 |
| `version` 不為 5，或缺少 `apiRevision: "5.3"` | 前端與後端不同版本，請更新後端並**建立新部署版本** |
| `ok:false`、提到 `setup()` 或找不到工作表 | 執行 `setup()`；確認 App Script 綁定正確 Google Sheet，必要時設定 `RA5_SHEET_ID` |
| `adminConfigured:false` | 在指令碼屬性設定 `RA5_ADMIN_PASSWORD`（至少 12 字），不是寫在程式內 |
| 健康檢查正常，但講師密碼錯誤 | 輸入的密碼與 `RA5_ADMIN_PASSWORD` 不一致；請在專案設定確認 |
| 健康檢查正常，但提交遲遲沒有回條 | 查看 Apps Script「執行作業」與 `RA5_寫入確認`；可能有後台權限或寫入錯誤 |

> **注意**：這份修復版在本機完成語法、模擬登入、講師開放與離線畫面測試，但本環境無法直接連通你的即時 Google Apps Script 或 GitHub Pages，因此無法替你確認目前線上部署的存取權、密碼或 Sheets 狀態。以上健康檢查最能判別目前的真正卡點。

## 安全與資料提醒

- 所有參與者都以姓名／暱稱找回進度，相同稱呼就可能存取同一份回應；不是正式身分驗證。
- 請避免在公開討論輸入學生姓名、病史、學校內部機密或其他可識別資訊。
- 講師密碼只儲存在 Apps Script 指令碼屬性；**不要上傳至公開 GitHub**。
