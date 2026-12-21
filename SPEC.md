# 規格文件 — 加密貨幣錢包管理系統（唯讀監控版）

## 1. 產品定位

- 單一使用者（或單一家庭／團隊）的多錢包唯讀監控儀表板
- 核心價值：不用逐一打開各家錢包 App，就能總覽所有地址的餘額、NFT、授權風險與資產分佈
- 繁體中文介面，手機優先（mobile-first），深淺色皆可讀

## 2. 安全紅線（不可妥協）

1. **唯讀**：系統只接受公開地址（watch-only），永不要求、永不儲存私鑰、助記詞、Keystore 或任何簽名能力
2. 所有「轉帳／撤銷／簽名」動作一律不在系統內執行，只提供查核結果與外部工具連結，動作由使用者在自己的錢包簽名
3. 分享截圖模式開啟時，地址（只留頭尾或全遮）、餘額、金額、NFT 編號一律遮蔽，且此模式不持久化（重整後回到關閉）
4. 範例與預設資料一律使用 DEMO 假資料，不預置任何真實地址

## 3. 資料模型

- **類別（Category）**：使用者自訂的分組，例如「冷錢包」「熱錢包」「交易所」「Solana」。可新增、改名、刪除（刪除類別不刪地址，地址移至未分類）
- **錢包地址（Wallet）**：屬於一個類別；欄位：標籤名稱、鏈（BTC／ETH／SOL／其他）、地址、備註
- **持倉快照（Holding）**：原生幣餘額、代幣清單（符號、數量、可選 USD 估值）、NFT／銘文清單（名稱、編號、合約）
- **交易所帳戶（Exchange Account）**：手動維護的法幣估值（無 API、不存金鑰），欄位：交易所名、幣別、金額、資料日期
- **授權紀錄（Approval）**：來自 revoke.cash 唯讀查核：錢包、鏈、spender、額度（有限／無限）、風險等級、查核日期

## 4. 功能規格

### 4.1 總覽
- 全資產總額（USD 與使用者選定法幣）
- **全資產圓餅圖（雙圖並列）**：固定同時顯示兩張圖——「依類別」與「依鏈」——並排或上下緊湊排列，不做單圖切換；每塊顯示名稱、金額、百分比，兩張圖各自加總 100%；小於 1% 合併為「其他」
- 各類別小計列表

### 4.2 類別分頁
- 每個類別一個分頁，列出其下所有地址卡片：標籤、地址（可一鍵複製）、原生幣餘額、代幣與 NFT 摘要
- 「快速複製區」：依類別分組，一鍵複製任一地址

### 4.3 使用者自助更新（本版重點）
- 新增／改名／刪除錢包類別
- 新增／移除監控地址，含 BTC（bc1q／bc1p／1／3 開頭）、ETH（0x 42 字元）、SOL（Base58 32–44 字元）格式驗證
- 代幣持倉、交易所金額可手動編輯並保存
- 所有自助更新皆即時反映在總覽與圓餅圖

### 4.4 餘額刷新

- **DEMO 隔離（必做）**：example-data 的 DEMO 地址是真實公開範例地址；DEMO 模式下刷新只更新查核時間，不以鏈上即時值覆寫 DEMO 餘額、不產生資產變化警報。切換為使用者真實地址後才啟用真正的即時刷新。此行為要在部署文件與建置提示中明載，不得讓安裝者自己踩到才發現。
- **種子載入橋接（必做）**：第一次打開時由系統自動把 example-data.json 載入儲存層（例如 getDashboard 時的 seedIfEmpty，或一個 populate action），必須冪等（重複打開不重複種入）；建置者不能假設資料會自己出現，這一層要在建置時主動補上。
- **文件優先序**：build-prompt.md 與本 SPEC 有任何不一致，一律以本 SPEC 為準。
- BTC：Esplora API，失敗時 fallback BlockCypher
- ETH：公開 JSON-RPC `eth_getBalance`
- SOL：Solana RPC `getBalance`
- 價格：公開報價 API（如 Kraken public ticker），僅供估值

### 4.5 Revoke 分頁
- 唯讀列出各 ETH 地址的授權與風險總覽，提供 revoke.cash 連結供使用者自行前往簽名撤銷
- 系統不代為撤銷

### 4.6 資安情報分頁
- 條列資安事件（標題、日期、等級、來源連結、與監控地址的關聯註記）
- 可由排程或手動更新

### 4.7 分享截圖模式
- 開關一切換，全站遮蔽地址、餘額、金額、NFT 編號；預設關閉、不持久化

## 5. GUI 設計規格（定版 v1.4，照此實作、不要自由發揮配色）

設計原則：**專業感來自緊湊、一致、資訊密度夠**——這是給自己每天看的資產儀表板，不是行銷頁。不要大留白、不要鬆散的排版、不要為了「設計感」拉開間距。

- **基底**：淺色主題。白底、深藍灰文字；卡片白底＋細邊框＋極輕陰影，分區用標題列與分隔線，不要整片深色或漸層裝飾。
- **主色**：藍色系主按鈕（如「確定」「重新整理」），紅色只用於資安警示橫幅與危險狀態，綠色用於正常／完成狀態；顏色各有固定語意、全站一致。
- **版面密度**：間距緊湊（區塊間隔約 12–16px、卡片內距約 12px），一屏能看到多筆資訊；字體層級靠字重與大小區分，不要靠放大留白。
- **圓餅圖**：標準多色色票即可；圖例緊貼圖表、名稱＋百分比＋金額對齊呈現；兩張圖（依類別／依鏈）並排或上下緊湊排列。
- **分頁與按鈕**：分頁籤簡潔（選中態底線或填色），按鈕小而明確、圓角小；表單欄位全寬、標籤在上方。
- **手機版**：單欄緊湊排列，資訊不縮小到看不清；頁尾品牌列置中完整顯示（規格見第 6 節）。

## 6. 品牌頁尾（標準欄位，可換部署者品牌、不可省略）

頁尾固定一列「內建官網廣告」：**logo 圖＋品牌名 hyperlink 一組**（二者缺一不可、不可只放文字）。品牌列必須 **embedded 在版型模板（template）中寫死**，每一頁自動帶上，不得做成資料欄位或可刪除的設定項。呈現規格：

- logo 圖使用本包 `assets/podcast-logo.png`（節目 logo 青綠白天版），頁尾顯示高度約 24–28px
- **品牌名本身就是 hyperlink**，連到官網；**頁面不得顯示 URL 原文**（不要把 https://… 印出來）
- 廣告字要小：約 12–13px、次要色，不搶主內容視覺

本包預設值：

> [logo 圖] 跟著C爸走步道（hyperlink → https://ccie11440.github.io/taipei-trails-podcast/，畫面只顯示品牌名）

## 7. 非功能需求

- 響應式版面，手機上可單手讀完總覽
- 公開 API 呼叫要有節流與失敗降級（單一地址抓取失敗不影響其他地址顯示）
- 資料保存在應用自身的儲存層，不經第三方分析服務

## 8. 裝置型號下拉選單（新增／編輯錢包與類別時）

「裝置」欄位必須是分組下拉選單（optgroup），把已知市售品牌盡量全列，不讓使用者自由打字；清單最後一項固定是「Others（自填）」，選到它才出現文字輸入框，不在清單中的品牌讓使用者自己填。清單依 2026 年現行市售陣容查證，部署者可增減，但不可改回自由輸入、不可拿掉 Others：

- 【Ledger】Ledger Stax、Ledger Flex、Ledger Nano Gen5、Ledger Nano X、Ledger Nano S Plus、Ledger Nano S（舊款）
- 【Trezor】Trezor Safe 7、Trezor Safe 5、Trezor Safe 3、Trezor Model T（舊款）、Trezor Model One（舊款）
- 【其他硬體錢包】SafePal S1 Pro、SafePal X1、Keystone 3 Pro、Tangem Wallet、Tangem Ring、ELLIPAL Titan 2.0、SecuX V20、SecuX W20、OneKey Pro、OneKey Classic、Cypherock X1、BitBox02 Nova、BitBox02、COLDCARD Q（Bitcoin 專用）、COLDCARD Mk5（Bitcoin 專用）、Blockstream Jade Plus（Bitcoin 專用）、Blockstream Jade（Bitcoin 專用）、NGRAVE ZERO、GridPlus Lattice1、CoolWallet Pro、CoolWallet S、KeepKey、D'CENT Biometric、Foundation Passport、Arculus、Bitkey、imKey Pro、BC Vault、Ballet Real
- 【軟體錢包】MetaMask、Phantom、Xverse、Rabby、Trust Wallet、Coinbase Wallet、Rainbow、Uniswap Wallet、OKX Wallet、Backpack、Solflare、Exodus、Electrum、Sparrow Wallet、BlueWallet、Keplr、SafePal App、Zerion、Tonkeeper、Leather、Jupiter Wallet、Enkrypt、Taho、Frame
- 【交易所】Kraken、Binance、Coinbase、OKX、Bybit、Bitget、KuCoin、Gate.io、MEXC、HTX、Bitstamp、Gemini、Crypto.com、Bitfinex、Upbit、MAX、BitoPro、ACE
- 【其他】Others（自填）

既有資料的裝置字串若不在清單內，編輯時自動歸 Others 並帶入原字串，不得遺失。

## 9. 使用者行為模擬驗收（實測必跑劇本）

驗收不准只看畫面有沒有出現，要「模擬真實使用者行為」逐項實跑：像一個第一次拿到系統的人，把下面每條流程從頭點到尾，記錄每步實際看到的結果，逐項 PASS／FAIL。任一步卡住、結果不符或需要猜，就是缺口，寫進缺口清單，不要自己腦補通過。

1. 第一次打開：總覽載入完成、兩張圓餅圖出現、百分比加總 100%、頁尾有 logo 圖＋品牌名 hyperlink（點下去會連到官網）
2. 新增錢包類別：填名稱、裝置下拉選「Ledger Stax」存檔 → 總覽出現新類別、圓餅圖多一塊
3. 在新類別新增地址：貼合法 BTC 地址成功；故意貼錯誤格式 → 被擋下並看得到原因
4. 新增時裝置選「Others（自填）」打一個清單外品牌 → 儲存成功；再打開編輯 → 自動歸 Others 且原字串還在
5. 類別改名 → 分頁標題與圓餅圖圖例同步變；刪除還有地址的類別 → 照規格被擋或地址移至未分類
6. 編輯代幣持倉與交易所金額 → 總覽總額與圓餅圖即時重算、數字對得起來
7. 按重新整理 → DEMO 模式下只更新查核時間、DEMO 餘額不被鏈上真實值覆寫、也不跳資產變化警報（換成真實地址後才驗真正的餘額更新與 USD 重算）；模擬單一地址查詢失敗 → 其他地址照常顯示且有提示
8. 開分享截圖模式 → 地址、金額、NFT 編號全遮蔽；關掉恢復；重新整理頁面後預設為關閉
9. Revoke 分頁：看得到授權清單與風險等級、revoke.cash 連結點得開；全站找不到任何私鑰／助記詞輸入欄位
10. 用手機尺寸把第 2–4 步再走一遍 → 不破版、按鈕點得到、下拉選單滾得動

## 10. 安裝過程驗證（跟第 9 節成對，缺一不可）

驗證分兩半：裝得起來（本節）＋用得順（第 9 節）。安裝過程本身就是產品的一部分，裝的人卡住就是部署包的缺口，不是裝的人的問題。

實測者只能拿「一行指令＋repo 連結」開始，全程記錄：
1. 從零開始計時：打開 repo → 讀 README → 貼 build-prompt → 建置完成 → 第一次打開看到總覽，共花多久
2. 每一個「停下來想、去猜、去翻第二份文件、想回頭問人」的點，逐項記進缺口清單：卡在哪一步、缺什麼資訊、最後怎麼解的
3. README 的前置條件是否齊全（缺工具、缺權限、缺檔案都要記）；build-prompt 是否真的能整段貼上就跑，中途需不需要人工補指令
4. example-data.json 是否一次載入成功；assets/podcast-logo.png 路徑是否正確、頁尾 logo 是否真的出現
5. 第一次打開的初始狀態是否與 README 驗收清單描述一致；不一致處逐項記錄

結論格式：安裝總耗時＋缺口清單（依嚴重度排序）＋逐項 PASS／FAIL。零缺口才准寫「安裝順暢」，有缺口先修包再複驗。
