# 緋隅空間制作所 Crimson Corner — 作品集網站（local 預覽版）

給潛在客戶看的純靜態作品集網頁。單頁、無框架、無建置步驟。

## 預覽

```bash
cd /Users/michael/Downloads/CC
python3 -m http.server 8642
# 開 http://localhost:8642
```

或直接雙擊 `index.html`（Google 字體需要網路，離線時回落系統襯線字體）。

## 結構

```
index.html            單頁：Hero／品牌／服務／作品集／聯絡
assets/css/style.css  全部樣式（變數在 :root）
assets/js/main.js     選單、scroll reveal、lightbox
assets/images/        work-01..12.jpg（取自公開 IG 貼文，1440px）
```

## 設計語言（取自其 IG 品牌語彙）

- 色：奶茶白底 `#f5f0e8`、深咖墨字 `#2b2420`、黃銅金 `#a8845c`、印度紅跳色 `#7e3b2e`
- 字：Noto Serif TC（中）＋ Cormorant Garamond（西文）
- 形：拱門圓弧框（呼應其貼文裡大量拱門／圓弧語彙）、細金線、大字級留白

## 作品集分組（對應其真實案件）

| 檔案 | 案件 |
|---|---|
| work-01/02/03 | 高雄 rich one（更衣／臥室／客廳） |
| work-04/05/06 | 高雄新成屋（餐廚／電視牆／客廳） |
| work-07/08/09 | 台南陳宅（臥室／客廳／玄關） |
| work-10/11/12 | 台南松丹達麗（主牆／臥室／廚房） |

## 注意

- **圖片版權**：目前為 local 預覽用，取自公開社群貼文。正式上線前需向公司取得圖片授權或改用其提供之原始圖；頁腳已標註此狀態。
- 聯絡資訊（電話 0985512010、LINE @776onrqt、IG @crimson_corner_design）取自其公開貼文。
- IG 簡介地址（左營區明誠二路226號）與公司登記地址（鳳山區五甲一路596號）不同，本頁未放地址，上線前請與公司確認。