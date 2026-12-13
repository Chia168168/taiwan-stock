# 台股追蹤網站

深色版台股追蹤頁：追蹤清單卡片、AI追蹤強勢股、破底反彈候選、高檔回檔警戒、
成交量/成交額、漲停/跌停、
指數貢獻、法人買賣超、融資增減排行，點任一檔看日K線明細與相關新聞。
紅漲綠跌，上市＋上櫃合併（不含 ETF、權證、興櫃）。

資料由 `update_data.py` 抓證交所／櫃買中心盤後公開資料與 Yahoo Finance，
寫入 `data.json`；GitHub Actions 平日台北時間 14:10、15:30、21:30 自動更新並重新部署。

## 部署步驟（GitHub Pages，免費）

1. 登入 GitHub，右上角「＋」→「New repository」，名稱隨意（例如 `taiwan-stock-site`），
   選 **Public**，不要勾選加入 README，按「Create repository」。
2. 在新倉庫頁面點「uploading an existing file」，把這個資料夾裡的**所有檔案**
   （含 `.github` 資料夾、`index.html`、`data.json`、`update_data.py`、`.nojekyll`、`README.md`）
   拖進去，按「Commit changes」。
   - 注意：`.github/workflows/update.yml` 的資料夾結構要保留。
     如果拖放時 `.github` 沒被上傳，改用「Add file → Create new file」，
     檔名輸入 `.github/workflows/update.yml`，把內容貼上再 commit。
3. 進倉庫的 **Settings → Pages**，Source 選 **GitHub Actions**。
4. 進 **Settings → Actions → General**，確認 Actions 是啟用的；
   「Workflow permissions」選 **Read and write permissions** 後存檔。
5. 進 **Actions** 分頁，點左邊「更新台股資料並部署網站」→「Run workflow」手動跑一次。
   跑完（綠色勾勾）後，Settings → Pages 上面會出現網站網址，
   格式像 `https://你的帳號.github.io/taiwan-stock-site/`，把這個連結傳給朋友就能看。

之後平日 14:10（量額、漲跌停、指數貢獻、AI強勢股）、15:30（法人買賣超）、
21:30（融資增減）台北時間會自動抓新資料、更新網站，不用手動操作。
假日或資料還沒公布時，會保留前一交易日資料並標明日期。

## 本機預覽

```bash
python3 -m http.server 8000
# 瀏覽器開 http://localhost:8000
```

手動更新資料：

```bash
python3 update_data.py
```

## 注意

- 排行與 AI 強勢股評分僅供參考，非投資建議。
- Yahoo Finance 或證交所／櫃買中心任一來源暫時失敗時，該區塊保留舊資料與原日期，
  不會用假數字補。
