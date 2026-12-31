# 宜康中醫診所｜衛教文章總目錄（INDEX）

本 repository（`linguanyuu-stack/Clinic-Articles`）採用「出版部與研究實驗室分離」架構，集中管理宜康中醫診所四大主題之**衛教文章、官網網頁、臨床實證報告成品、插圖成品與共用樣式資源**。  
各主題之原始文獻 PDF（`papers/`）、產圖腳本（`_gen/`）與製作工具（`kit/`）皆保留於各自獨立的來源 repo：
- **GERD 研究庫**：`https://github.com/linguanyuu-stack/Gastro`
- **Cough 研究庫**：`https://github.com/linguanyuu-stack/Respiratory`
- **Fat Loss 研究庫**：`https://github.com/linguanyuu-stack/Fat-Loss`
- **Insomnia 研究與圖版製作庫**：`https://github.com/linguanyuu-stack/Insomnia`
- **官網主站**：`https://github.com/linguanyuu-stack/TCM-Clinic`

---

## 資料夾結構總覽

```text
Clinic-Articles/
├── _shared/                 # 共用 CSS、JS、字體、水墨背景圖、衛教免責聲明、多語系對照表
├── content/
│   ├── gerd/                # 胃食道逆流（GERD）文章與文獻核驗紀錄
│   ├── cough/               # 慢性咳嗽（Cough）文章與臨床實證報告
│   ├── fat-loss/            # 護肌減脂（Fat Loss）文章、官網頁與實證報告成品
│   └── insomnia/            # 失眠（Insomnia）文章、官網頁、圖解讀本與插圖成品
└── INDEX.md                 # 本總目錄
```

---

## 共用資源（`_shared/`）

| 檔案 | 說明 | 來源 |
|---|---|---|
| `_shared/journal.css` | 官網衛教頁共用排版與主題樣式 | `TCM-Clinic/yikang-website/journal.css` |
| `_shared/journal.js` | 官網衛教頁共用互動腳本（章節進度、字級切換、轉場） | `TCM-Clinic/yikang-website/journal.js` |
| `_shared/fonts.css` | 共用字體設定（Noto Serif TC / Noto Sans TC 系統後備） | 新建立 |
| `_shared/ink0.webp` ～ `ink3.webp` | 官網衛教頁水墨背景圖（4 張） | `TCM-Clinic/yikang-website/` |
| `_shared/disclaimer.html` / `disclaimer.md` | 衛教免責聲明共用區塊（中英雙語） | 新建立 |
| `_shared/i18n-glossary.md` | 四大主題與中醫術語中英對照表 | 新建立 |

---

## 一、胃食道逆流（`content/gerd/`）

| 標題 | 路徑 | 狀態 | 來源 |
|---|---|---|---|
| 胃食道逆流怎麼那麼難好？——明明吃了好幾年西藥，問題到底卡在哪？ | `content/gerd/01_胃食道逆流怎麼那麼難好_科普篇.md` | 草稿／科普完成（尚未轉官網 HTML） | [Gastro repo](https://github.com/linguanyuu-stack/Gastro)（`gerd/`） |
| 胃食道逆流很久了，難道不能小酌或吃甜的？——醫師的「80/20 快樂養胃」減害攻略 | `content/gerd/02_胃食道逆流能不能小酌吃甜_科普篇.md` | 草稿／科普完成（尚未轉官網 HTML） | [Gastro repo](https://github.com/linguanyuu-stack/Gastro)（`gerd/`） |
| 胃食道逆流科普篇｜文獻全文核驗紀錄（14 / 14 全數完成） | `content/gerd/待調閱清單_胃食道逆流.md` | 已核驗 | [Gastro repo](https://github.com/linguanyuu-stack/Gastro)（`gerd/`） |
| 胃食道逆流能不能小酌吃甜｜文獻全文核驗紀錄（10 / 10 全數完成） | `content/gerd/待調閱清單_胃食道逆流小酌吃甜.md` | 已核驗 | [Gastro repo](https://github.com/linguanyuu-stack/Gastro)（`gerd/`） |

---

## 二、慢性咳嗽（`content/cough/`）

| 標題 | 路徑 | 狀態 | 來源 |
|---|---|---|---|
| 為什麼咳嗽那麼難好？——當你的氣管「煙霧偵測器」壞掉了 | `content/cough/01-why-cough-is-so-hard-to-cure.md` | 草稿／科普完成 | [Respiratory repo](https://github.com/linguanyuu-stack/Respiratory)（`cough/articles/`） |
| 久咳不只是「很吵」而已：從漏尿、暈倒到肋骨裂開，咳嗽到底會牽連全身多少事？ | `content/cough/02-how-chronic-cough-affects-whole-body.md` | 草稿／科普完成 | [Respiratory repo](https://github.com/linguanyuu-stack/Respiratory)（`cough/articles/`） |
| 中醫看咳嗽：為什麼不是「有咳就壓」，更不是每個人都能喝同一罐止咳藥水？ | `content/cough/03-tcm-view-on-cough-and-antitussive-myths.md` | 草稿／科普完成 | [Respiratory repo](https://github.com/linguanyuu-stack/Respiratory)（`cough/articles/`） |
| 不吃藥也能少咳 41%？醫師教你的喉部自救術，以及難治性久咳的最新療法 | `content/cough/04-drug-free-cough-control-and-new-treatments.md` | 草稿／科普完成 | [Respiratory repo](https://github.com/linguanyuu-stack/Respiratory)（`cough/articles/`） |
| 咳嗽：生理病理、藥理進展與中西醫實證整合報告（HTML） | `content/cough/report.html` | 實證報告定稿 | [Respiratory repo](https://github.com/linguanyuu-stack/Respiratory)（`cough/`） |
| 咳嗽：生理病理、藥理進展與中西醫實證整合報告（PDF） | `content/cough/cough-evidence-report.pdf` | 實證報告定稿 | [Respiratory repo](https://github.com/linguanyuu-stack/Respiratory)（`cough/`） |
| 待調閱文獻清單（咳嗽臨床實證報告 v1.2） | `content/cough/待調閱清單.md` | 文獻追蹤 | [Respiratory repo](https://github.com/linguanyuu-stack/Respiratory)（`cough/`） |

---

## 三、護肌減脂（`content/fat-loss/`）

### 衛教文章（Markdown）

| 標題 | 路徑 | 狀態 | 來源 |
|---|---|---|---|
| 《減重不是把自己餓小一號：中醫診間的「護肌減脂」大白話》 | `content/fat-loss/articles/01_護肌減脂科普五篇_醫師口吻版.md` | 已轉官網 HTML（`web/weight.html`） | `Fat-Loss/clinic-articles/` |
| 《我就是不想練，但又想守住肌肉——中醫診間的「懶人護肌飲食」大白話》 | `content/fat-loss/articles/06_不想練也想守住肌肉_懶人護肌飲食科普篇.md` | 已轉官網 HTML（`web/food.html`） | `Fat-Loss/clinic-articles/` |
| 《吃素、不愛吃肉怎麼湊蛋白質？中醫診間的「素食護肌」大白話》 | `content/fat-loss/articles/07_吃素與不愛吃肉怎麼湊蛋白質_素食護肌科普篇.md` | 草稿／待上官網 | `Fat-Loss/clinic-articles/` |
| 《「醫師，你叫我注意肌肉量、甚至要增肌，可我怎麼體重越來越重？！」》 | `content/fat-loss/articles/08_增肌怎麼體重越來越重_體重迷思科普篇.md` | 草稿／待上官網 | `Fat-Loss/clinic-articles/` |
| 《體重計只是參考工具：它壓根分不出你身上多的是「黃金」還是「垃圾」》 | `content/fat-loss/articles/09_體重計只是參考工具_分不清黃金還是垃圾科普篇.md` | 草稿／待上官網 | `Fat-Loss/clinic-articles/` |

### 官網衛教頁（HTML + 圖片）

| 標題 | 路徑 | 狀態 | 來源 |
|---|---|---|---|
| 減重不是把自己餓小一號：中醫診間的「護肌減脂」大白話 | `content/fat-loss/web/weight.html`（含 `weight.webp`） | 已發佈版（路徑已更新） | `TCM-Clinic/yikang-website/` |
| 我就是不想練，但又想守住肌肉——中醫診間的「懶人護肌飲食」大白話 | `content/fat-loss/web/food.html` | 已發佈版（路徑已更新） | `TCM-Clinic/yikang-website/` |

### 實證報告與附屬資料

| 標題 | 路徑 | 狀態 | 來源 |
|---|---|---|---|
| 減重與骨骼肌代謝：從身體組成判讀到復胖防禦的臨床醫學實證報告（HTML） | `content/fat-loss/report.html` | 實證報告定稿 | `Fat-Loss/` |
| 減重與骨骼肌代謝_臨床實證報告（PDF） | `content/fat-loss/減重與骨骼肌代謝_臨床實證報告.pdf` | 實證報告定稿 | `Fat-Loss/` |
| 待調閱與全文二次核驗清單 | `content/fat-loss/待調閱清單.md` | 文獻追蹤 | `Fat-Loss/` |
| 醫師專屬科普寫作語氣設定檔 | `content/fat-loss/醫師寫作語氣設定檔.md` | 寫作規範 | `Fat-Loss/clinic-articles/` |
| 參考文獻 PDF（8 篇） | 保留於 `Fat-Loss/papers/` | 獨立研究庫（不重複收入） | [Fat-Loss repo](https://github.com/linguanyuu-stack/Fat-Loss) |

---

## 四、失眠（`content/insomnia/`）

### 衛教文章（Markdown 草稿）

| 標題 | 路徑 | 狀態 | 來源 |
|---|---|---|---|
| 睡不著看中醫，真的都只開「酸棗仁」嗎？ | `content/insomnia/articles/clinic_article_01_tcm_insomnia_myths.md` | 已轉官網 HTML（`web/sleep.html`） | Google Drive `中醫診所官網_失眠專區文章` |
| 阿公阿嬤凌晨四點就醒來，真的是嚴重失眠嗎？ | `content/insomnia/articles/clinic_article_02_elderly_early_waking_family.md` | 已轉官網 HTML（`web/dawn.html`） | Google Drive `中醫診所官網_失眠專區文章` |
| 想減安眠藥，為什麼前三天特別睡不著？ | `content/insomnia/articles/clinic_article_03_sleeping_pill_tapering.md` | 已轉官網 HTML（`web/taper.html`） | Google Drive `中醫診所官網_失眠專區文章` |
| 半夜熱醒、整晚作夢越睡越累？ | `content/insomnia/articles/clinic_article_04_menopause_hotflash_dreams.md` | 已轉官網 HTML（`web/heat.html`） | Google Drive `中醫診所官網_失眠專區文章` |
| 褪黑激素、GABA、睡前小酌真的助眠嗎？ | `content/insomnia/articles/clinic_article_05_melatonin_gaba_alcohol_myths.md` | 已轉官網 HTML（`web/myths.html`） | Google Drive `中醫診所官網_失眠專區文章` |
| 打鼾、腿像有蟲爬、作夢會打人？ | `content/insomnia/articles/clinic_article_06_sleep_mimics_red_flags.md` | 已轉官網 HTML（`web/flags.html`） | Google Drive `中醫診所官網_失眠專區文章` |

### 官網衛教頁（HTML + 圖片）

| 標題 | 路徑 | 狀態 | 來源 |
|---|---|---|---|
| 睡不著看中醫，真的都只開「酸棗仁」嗎？ | `content/insomnia/web/sleep.html`（含 `sleep.webp`） | 已發佈版（路徑已更新） | `TCM-Clinic/yikang-website/` |
| 阿公阿嬤凌晨四點就醒來，真的是嚴重失眠嗎？ | `content/insomnia/web/dawn.html`（含 `dawn.webp`） | 已發佈版（路徑已更新） | `TCM-Clinic/yikang-website/` |
| 想減安眠藥，為什麼前三天特別睡不著？ | `content/insomnia/web/taper.html`（含 `taper.webp`） | 已發佈版（路徑已更新） | `TCM-Clinic/yikang-website/` |
| 半夜熱醒、整晚作夢越睡越累？ | `content/insomnia/web/heat.html`（含 `heat.webp`） | 已發佈版（路徑已更新） | `TCM-Clinic/yikang-website/` |
| 褪黑激素、GABA、睡前小酌真的助眠嗎？ | `content/insomnia/web/myths.html` | 已發佈版（路徑已更新） | `TCM-Clinic/yikang-website/` |
| 打鼾、腿像有蟲爬、作夢會打人？ | `content/insomnia/web/flags.html` | 已發佈版（路徑已更新） | `TCM-Clinic/yikang-website/` |

### 圖解讀本、插圖素材與索引

| 標題 | 路徑 | 狀態 | 來源 |
|---|---|---|---|
| 重新認識失眠：給中醫師的由淺入深讀本（圖解版） | `content/insomnia/重新認識失眠_圖解版.html` | 定稿 | `Insomnia/` |
| 重新認識失眠・民眾版 | `content/insomnia/重新認識失眠_民眾版.html` | 定稿 | `Insomnia/` |
| 原始稿（醫師版 / 民眾版） | `content/insomnia/original.html`、`content/insomnia/public/source.html` | 原始稿歸檔 | `Insomnia/` |
| 圖解版插圖（26 組 HTML/PNG 成品） | `content/insomnia/figs/` | 成品素材（產圖腳本在原 repo） | `Insomnia/figs/` |
| 民眾版插圖（10 組 HTML/PNG 成品） | `content/insomnia/figs_public/` | 成品素材（產圖腳本在原 repo） | `Insomnia/figs_public/` |
| 產圖腳本（`_gen/`）與製作工具（`kit/`） | 保留於 `Insomnia/` repo | 獨立研究／製作庫（不重複收入） | [Insomnia repo](https://github.com/linguanyuu-stack/Insomnia) |
| Insomnia 專案索引 | `content/insomnia/00_Insomnia_專案索引.md` | 索引備份 | Google Drive |

*(註：Google Drive 上另有 `Insomnia Ep.01` 動畫專案影片、字幕與 zip 備份檔，屬影音專案，未搬入此文章 repo。)*

---

## 備註
- 所有 `content/*/web/*.html` 的共用 CSS/JS/水墨背景路徑已更新為 `../../../_shared/...`，返回主站連結已更新為 `https://linguanyuu-stack.github.io/TCM-Clinic/yikang-website/index.html#insomnia` 與 `#weight`。
- 經全站掃描驗證，所有 HTML 檔的本機相對路徑皆可正常解析，無破圖或缺失檔案。
