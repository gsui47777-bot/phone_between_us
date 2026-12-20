# 手機空間（GitHub 版）

一個仿 iPhone 的個人自介網站。這個資料夾有兩個頁面：

- `builder.html`：搭建頁（你自己用，可編輯）
- `index.html`：展示頁（給別人看，只能瀏覽與點擊）

## 一、放上 GitHub

1. 在 GitHub 建立一個新的 public repository（例如 `my-phone`）。
2. 點 **Add file → Upload files**，把 `builder.html`、`index.html`、`README.md` 拖進去，按 Commit。
3. 進 **Settings → Pages**，Source 選 **Deploy from a branch**，Branch 選 `main`、資料夾 `/ (root)`，按 Save。
4. 等一兩分鐘，網址會是 `https://你的帳號.github.io/my-phone/`。

## 二、搭建

1. 開啟 `https://你的帳號.github.io/my-phone/builder.html`。
2. 按「編輯」開始：換背景、拖曳 APP、調整所有照片的顯示範圍、建立相簿、設定天數卡下方要顯示的內容、鎖定畫面句子等。
3. 內容會自動存在這個瀏覽器裡（IndexedDB）。換裝置或清除瀏覽器資料前，請到「輸出 → 匯出設定檔」備份，之後可在新的瀏覽器「匯入設定檔」。

## 三、輸出展示版

1. 在搭建頁按「輸出」，填寫分享標題、說明；上傳後的展示網址可之後再補。
2. 按「匯出展示版（index.html）」，瀏覽器會下載新的 `index.html`。
3. 回到 GitHub repository，上傳這個 `index.html` 覆蓋舊的，約一分鐘後生效。
4. 分享 `https://你的帳號.github.io/my-phone/` 給大家。

## 四、貼到社群

- 「輸出 → 複製貼文文字」會複製標題、說明與網址，直接貼到貼文裡。
- 想讓連結顯示預覽圖：在「預覽圖網址」填入一張 https 圖片的網址（例如把圖片也傳到同一個 repository，再用它的 github.io 網址），並重新匯出。
- 「複製內嵌碼」是 iframe，只有允許嵌入網頁的平台（部落格、Notion 等）才能用；多數社群貼文只能放連結。

## 注意

- 照片會直接存進 `index.html`，檔案越大載入越慢。GitHub 網頁上傳單檔上限約 25 MB，repository 建議小於 1 GB。匯出時會提示檔案大小。
- 展示頁會顯示你匯入的所有內容，請不要放不想公開的照片或文字。
