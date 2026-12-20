# Pickleball Review · Singles Issue (單打特輯, 2026.12)

單檔雙語雜誌頁：匹克球單打的六個決定（單打思維、發球、接發上網、第三拍、站位、穿越與防守）。內容對照 USA Pickleball 2026 年版規則、PPA 職業選手 Ryan Fu 的單打影片與公開教學資料；查不到來源的內容標為本刊觀點，完整來源列在第 8 頁。版型沿用策略特輯（pb-strategy-four）。

- `index.html`：靜態網站，無需建置。`?lang=en` / `?lang=zh`，`#1`–`#8`，鍵盤 ← →。
- `film/`：3D 影片版《一個人顧全場》（約 2 分 48 秒，中英雙語），沿用接發球影片（ninjapb-return-film）的 Three.js 引擎與小忍者模型；`?lang=en`、`#serve` `#return` `#third-shot` `#position` `#coach` 可直達章節。
- 封面內嵌影片：第一頁的影片封面與章節按鈕會在頁內開啟播放器（`film/?embed=1&autoplay=1`），Esc、關閉鈕或瀏覽器返回都能關掉；Safari 若擋下自動聲音，影片會先靜音播放並提示點喇叭開聲音。
- 線上版由 Vercel 自 `main` 自動部署。
- Coach Ninja 為 Six Zero 官方品牌推廣大使；頁面上的折扣碼與連結為其推廣用途。
