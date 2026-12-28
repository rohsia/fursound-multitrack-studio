# FurSound 多音軌雲端錄音室

FurSound 人聲樂團多音軌雲端錄音室，是一個單檔網頁 App，專為人聲樂團（A Cappella）分軌錄音、對齊與混音協作設計。

線上使用：https://rohsia.github.io/fursound-multitrack-studio/

## 功能

- 20+ 音軌：預設 20 軌，可依團員人數增減（最多 32 軌），支援團員名單與聲部標記。
- 鳴槍倒數：錄音前倒數提示，幫助所有人從同一個時間點開始。
- 微調對齊：逐軌微調時間偏移，修正各裝置錄音的起始落差。
- Google Drive 雲端儲存：專案與音檔可儲存到自己的 Google Drive，方便跨裝置與團員協作。
- 單檔 App：整個錄音室就是一個 `index.html`，不需安裝、不需建置，瀏覽器打開即可使用。

## 使用方式

1. 開啟線上版網址，或下載 `index.html` 後用瀏覽器直接開啟。
2. 允許瀏覽器使用麥克風。
3. 設定團員名單與聲部，選擇要錄製的音軌。
4. 按下錄音，跟著鳴槍倒數開始演唱。
5. 錄完後逐軌試聽，必要時用微調對齊修正時間偏移。
6. 完成後儲存專案；若已設定 Google Drive，可同步到雲端。

## Google Drive OAuth Client ID 設定

雲端儲存功能需要你自己的 Google OAuth Client ID（本 repo 不內含任何 Client ID 或密鑰，設定欄位預設空白，請自行填入）：

1. 前往 [Google Cloud Console](https://console.cloud.google.com/)，建立或選擇一個專案。
2. 在「API 和服務」中啟用 **Google Drive API**。
3. 設定「OAuth 同意畫面」（使用者類型選外部，填寫應用程式名稱與聯絡信箱）。
4. 在「憑證」中建立 **OAuth 用戶端 ID**，應用程式類型選「網頁應用程式」。
5. 在「已授權的 JavaScript 來源」加入你使用錄音室的來源，例如線上版的 `https://rohsia.github.io`（若自行部署，請改成你自己的網域；本機測試可加 `http://localhost`）。
6. 建立後複製產生的 **Client ID**（格式如 `xxxx.apps.googleusercontent.com`）。
7. 回到錄音室介面，將 Client ID 貼入設定欄位並儲存，即可登入 Google Drive 使用雲端儲存。

注意：Client ID 是公開識別碼，可以填在前端；但請勿把 Client Secret 或任何密鑰寫進程式碼或公開 repo。

## 授權

本專案採用 [MIT 授權](LICENSE)，Copyright Rohsia。
