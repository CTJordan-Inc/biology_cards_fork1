# Biology Cards v1

Biology Cards 是一款以分子生物學構築卡牌的策略對戰 prototype。玩家透過收集鹼基、構築細胞、進化到器官、組合各系統，最後與對手較量能量、生命值與場上格局。

## 目前狀態
- 靜態前端原型（`index.html` + `styles.css` + `app.js`）。
- `scripts/simulate.js` 可透過 headless 自動對局，幫助試驗平衡。
- 各種設計與素材說明可以在 `setting.md`、`progress.md`、`docs/` 中找到。

## 快速上手
1. `git clone` 或進入 repo 之後，務必走 `npm install` 取得工具依賴（目前只有 `http-server`）。
2. 請先建立你的 fork / branch（e.g. `git remote add fork git@github.com:CTJordan-Inc/biology_cards_fork1.git` 然後 `git checkout -b JordanPetAlpha/dev`）。
3. 用 `npm run start` 啟動本地網頁伺服器，然後開啟 `http://localhost:4173` 檢視原型。

## 開發命令
| 指令 | 說明 |
| --- | --- |
| `npm run start` | 啟動 http-server，快速預覽 `index.html`。加了 `-c-1` 避免快取。 |
| `npm run simulate` | 執行 50 場自動對局，輸出勝負、回合與達成階段的 summary。 |
| `npm run simulate -- 100` | 傳 參數給 `scripts/simulate.js`，模擬更多場次以取得更穩定的統計。

## 範例資料與資料夾
- `data/mvp-cards.json`：初期設計的卡表與配方集合，可當作未來轉換資料格式的基礎。
- `docs/`：目前細節資料（v1 平衡、卡圖 prompt 等）。
- `assets/card-art/`：SVG 卡圖素材，目前已連到 `app.js`。

## 建議工作流程
1. 先讀 `progress.md` 了解已完成的機制與決策。  
2. 針對要改的部分（數值、 UI、 AI 等）先在 `app.js` 內部尋找相關函式。  
3. 修改完成後 `npm run simulate` 驗證自動對局行為，必要再手動操作 UI。  
4. 產出 patch / branch，推到`fork`後開 PR 回原始 repo。

## 其他
- 若需要新增資料結構（例如更多卡牌），可在 `CARD_LIBRARY` 與 `RECIPES` 上擴充，或將它們拆成 `data` 的 JSON 檔再 `fetch`。
- 若期待更完整開發體驗，可再導入 bundler / TypeScript。這份 repo 現在以純 JS 為核心，調試時建議用開發者工具觀察 `state` 物件與 `log`。
