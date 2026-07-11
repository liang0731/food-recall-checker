# 食安下架商品・發票比對工具

這是一個純前端的靜態網頁工具，用來協助使用者比對自己的電子發票載具消費明細，檢查是否曾購買公告下架或回收的食品品項。

使用者只需要從財政部電子發票整合服務平台下載「載具消費明細」CSV，將檔案拖曳到頁面中，工具就會在瀏覽器內完成比對，列出完全符合與疑似相似的消費紀錄。

## 重要聲明

本工具篩選出的商品僅供參考使用，實際是否屬於下架、回收或退款範圍，仍應以食藥署、地方衛生局、業者公告及實際批號／效期認定為準。

目前清單主要依食藥署公告內容整理，台糖相關品項尚未列入本工具比對清單。

## 功能

- 支援上傳一個或多個電子發票載具消費明細 CSV 檔。
- 內建預防性下架產品清單，共 440 項。
- 自動比對商品名稱是否完全符合公告品項。
- 自動忽略部分包裝或地區標記，例如 `(金馬)`、`(離)`、`(區)`、`(蔬)`。
- 對於較泛用的品名，會額外核對發票賣方與公告業者，降低誤判。
- 顯示符合紀錄的日期、商家、地點、統編、發票號碼、商品與金額。
- 提供「疑似相似」清單，方便人工再次確認。
- 可下載完全符合清單與疑似相似清單 CSV。
- 所有比對皆在使用者瀏覽器內完成，不會上傳發票檔案到伺服器。

## 使用方式

1. 前往 [財政部電子發票整合服務平台](https://www.einvoice.nat.gov.tw)。
2. 登入後查詢並匯出「載具消費明細」CSV。
3. 開啟本工具網頁。
4. 將一個或多個 CSV 檔拖曳到上傳區，或點擊上傳區選取檔案。
5. 點選「開始比對」。
6. 檢視完全符合與疑似相似結果，必要時下載 CSV 供後續人工核對使用。

## 供人直接使用

- GitHub Pages：https://liang0731.github.io/food-recall-checker/
- Cloudflare：https://food-recall-checker.ycliang.workers.dev/
- Netlify：https://food-recall-checker.netlify.app/

## 資料來源與參考文件

- 食藥署專頁：https://www.fda.gov.tw/tc/site.aspx?sid=13702&r=1895626556
- 食藥署提供清單：https://www.fda.gov.tw/tc/site.aspx?sid=13707&r=194834473
- 232項產品清單：[sources/232-products.pdf](sources/232-products.pdf)
- 預防性下架產品清單（115.7.9 更新，440項）：[sources/preventive-recall-products.pdf](sources/preventive-recall-products.pdf)
- 預防性下架產品清單（115.7.8 版，401項）：[sources/preventive-recall-products-115-07-08-401.pdf](sources/preventive-recall-products-115-07-08-401.pdf)

## 本機使用

本工具是單一靜態頁面，直接開啟 `index.html` 即可使用。

```powershell
start index.html
```

macOS 可使用 `open index.html`，Linux 可使用 `xdg-open index.html`，也可以在檔案總管或 Finder 中直接開啟。

## 專案結構

```text
.
├── index.html
├── README.md
├── sources/
│   ├── 232-products.pdf
│   ├── preventive-recall-products-115-07-08-401.pdf
│   └── preventive-recall-products.pdf
└── wrangler.jsonc
```

## 部署

這是一個靜態網站，可部署到 GitHub Pages、Cloudflare Pages、Netlify、Vercel，或任何靜態檔案主機。

Cloudflare Workers / Pages 可使用 `wrangler.jsonc` 中的 assets 設定，將 repo 根目錄作為靜態資源目錄。
