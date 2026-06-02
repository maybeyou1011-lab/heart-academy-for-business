# 企業內訓邀約頁（獨立版）

把心學院站內的 `/for-business` 抽出來、做成一頁純靜態網頁，方便單獨拿去推廣（投廣告、貼連結、放 LINE/FB）。

## 它怎麼運作

- 整頁就一個 `index.html`，沒有後端、沒有資料庫、沒有打包，丟到哪都能跑。
- 表單送出時，直接打心學院的後台 API：
  `https://maybeyou-heart.zeabur.app/api/for-business`
- 資料一樣進**心學院資料庫**，後台 `/admin/business-inquiries` 照常看得到、不用另外管一個試算表。
- 跨網域已在心學院 API 開好 CORS，所以放在任何網域（GitHub Pages、Cloudflare Pages…）都送得出去。

## 換網域 / 換後台

只要改 `index.html` 最上面那一行：

```js
const API_URL = "https://maybeyou-heart.zeabur.app/api/for-business";
```

## 部署到 GitHub Pages（推薦，免費）

帳號用 `maybeyou1011-lab`。

1. 在 GitHub 開一個新 repo（例如 `heart-academy-for-business`），設為 Public。
2. 把這個資料夾裡的 `index.html` 上傳進去。
3. repo 的 Settings → Pages → Source 選 `main` 分支、`/ (root)`，存檔。
4. 等一兩分鐘，網址會長這樣：
   `https://maybeyou1011-lab.github.io/heart-academy-for-business/`
5. 之後要改內容，直接改 `index.html` 再 push 即可。

## 測試

打開頁面，填完 5 步驟送出，去心學院後台 `/admin/business-inquiries` 應該會看到那一筆。測試用的假資料記得在後台刪掉。

## 跟原本心學院那頁的關係

- 心學院站內的 `/for-business` 原樣保留，沒有動它。
- 這份是「複刻＋抽掉心學院外殼」的獨立版，外觀、欄位、送出格式都跟原版一致，兩邊送進同一個資料庫。
