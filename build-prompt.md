# Build Prompt — 整段複製貼給你的 AI

請照下面規格，幫我建一個「加密貨幣錢包管理系統（唯讀監控版）」網頁應用：

## 安全紅線（最重要，先做到）
- 這是唯讀（watch-only）系統：只接受公開錢包地址，**永遠不要**做任何要求輸入私鑰、助記詞、Keystore 的欄位或功能，也不要儲存任何這類資料
- 轉帳、撤銷授權、簽名都不在系統內做；系統只顯示查核結果與外部工具連結

## 功能
1. **類別分頁**：預設類別「冷錢包、Hot Wallet、Soft Wallet、交易所」（與 example-data.json 一致），每個類別一個分頁，列出地址卡片（標籤、地址一鍵複製、原生幣餘額、代幣與 NFT 摘要），外加一個「快速複製區」依類別分組列出所有地址
2. **總覽頁**：全資產總額，以及**雙圓餅圖並列**——同時顯示「依類別」與「依鏈」兩張圖，不做單圖切換；「依鏈」圖的桶＝資料中實際出現的每條鏈各一桶（BTC／ETH／SOL／BNB……有幾條鏈就幾桶，不要寫死）＋一個「交易所法幣」桶；每塊顯示名稱、金額、百分比，兩張各自加總 100%，小於 1% 合併為「其他」。**法幣換算定案**：交易所 TWD 金額一律以固定常數 32 TWD/USD 換算成 USD 計入總額，常數集中定義於一處可改，全站只用這一個匯率。**勾稽定案**：錢包 usdValue＝原生幣估值＋代幣 usdValue 合計；總額＝全部錢包＋全部交易所（換算後）合計
3. **使用者可自行更新**：
   - 新增、改名、刪除錢包類別（刪除類別時地址移到未分類，不要刪掉地址）
   - 新增、移除監控地址，含格式驗證：BTC（bc1q／bc1p／1／3 開頭）、ETH（0x 開頭共 42 字元）、SOL（Base58、32–44 字元）
   - 代幣持倉與交易所帳戶金額可手動編輯並保存
   - 所有變更即時反映到總覽與圓餅圖
4. **餘額刷新**：BTC 用 Esplora API（失敗 fallback BlockCypher）、ETH 用公開 JSON-RPC eth_getBalance、SOL 用 Solana RPC getBalance；價格用公開報價 API 估值；單一地址失敗不要影響其他地址。**DEMO 隔離**：example-data 的 DEMO 地址是真實公開範例地址，DEMO 模式下刷新只更新查核時間、不覆寫 DEMO 餘額、不產生資產變化警報；換成真實地址後才啟用真正刷新
5. **Revoke 分頁**：唯讀列出各 ETH 地址在 revoke.cash 的授權查核摘要（spender、額度、風險等級、查核日期），附 revoke.cash 連結，註明撤銷需使用者自行到原站簽名
6. **資安情報分頁**：條列資安事件（標題、日期、等級、來源連結）
7. **分享截圖模式**：一個開關，開啟後全站遮蔽地址、餘額、金額、txid、NFT 編號（百分比與類別／幣種名稱保持可見）；編輯表單內的數值也要遮蔽或停用編輯，不得露出真實值；預設關閉，重新整理後自動回到關閉

## 資料
- 先用我提供的 example-data.json（全部是 DEMO 假資料）把畫面與功能做完，讓我驗收；之後我會自己把 DEMO 地址換成我的真實公開地址
- 資料要能持久保存（存在應用自己的儲存層）
- **種子載入要自己補橋接**：第一次打開時自動把 example-data.json 載入儲存層（seedIfEmpty 或 populate action），且冪等、不重複種入；不要假設貼上本提示就能直接跑完，schema／migration／種子這層落差由建置者補齊
- **文件衝突以 SPEC.md 為準**：本提示與 SPEC.md 不一致時，照 SPEC.md

## 驗收方式

完成後照 SPEC.md 第 9 節「使用者行為模擬驗收」＋第 10 節「安裝過程驗證」成對逐項實跑：模擬第一次拿到系統的使用者，把每個流程從頭點到尾，逐項記錄 PASS／FAIL；卡住或結果不符就是缺口，不要腦補通過。

## GUI 設計規格（照此實作，不要自由發揮配色）

- 專業感來自緊湊、一致、資訊密度夠：這是每天看的資產儀表板，不是行銷頁；不要大留白、不要鬆散排版
- 淺色主題：白底、深藍灰文字；卡片白底＋細邊框＋極輕陰影，分區用標題列與分隔線，不要整片深色或漸層裝飾
- 主色藍色系（主按鈕），紅色只給資安警示與危險狀態，綠色給正常／完成狀態，語意全站一致
- 間距緊湊：區塊間隔約 12–16px、卡片內距約 12px，一屏看到多筆資訊；字體層級靠字重與大小區分
- 圓餅圖用標準多色色票；圖例緊貼圖表，名稱＋百分比＋金額對齊
- 分頁籤簡潔（選中態底線或填色）；按鈕小而明確、圓角小；表單欄位全寬、標籤在上方；手機單欄緊湊排列

## 裝置型號下拉選單

新增／編輯錢包與類別時，「裝置」欄位用分組下拉選單（optgroup），把已知市售品牌盡量全列，不要自由打字；清單最後一項固定是「Others（自填）」，選到它才出現文字輸入框。清單（2026 年現行陣容）：
【Ledger】Ledger Stax、Ledger Flex、Ledger Nano Gen5、Ledger Nano X、Ledger Nano S Plus、Ledger Nano S（舊款）
【Trezor】Trezor Safe 7、Trezor Safe 5、Trezor Safe 3、Trezor Model T（舊款）、Trezor Model One（舊款）
【其他硬體錢包】SafePal S1 Pro、SafePal X1、Keystone 3 Pro、Tangem Wallet、Tangem Ring、ELLIPAL Titan 2.0、SecuX V20、SecuX W20、OneKey Pro、OneKey Classic、Cypherock X1、BitBox02 Nova、BitBox02、COLDCARD Q（Bitcoin 專用）、COLDCARD Mk5（Bitcoin 專用）、Blockstream Jade Plus（Bitcoin 專用）、Blockstream Jade（Bitcoin 專用）、NGRAVE ZERO、GridPlus Lattice1、CoolWallet Pro、CoolWallet S、KeepKey、D'CENT Biometric、Foundation Passport、Arculus、Bitkey、imKey Pro、BC Vault、Ballet Real
【軟體錢包】MetaMask、Phantom、Xverse、Rabby、Trust Wallet、Coinbase Wallet、Rainbow、Uniswap Wallet、OKX Wallet、Backpack、Solflare、Exodus、Electrum、Sparrow Wallet、BlueWallet、Keplr、SafePal App、Zerion、Tonkeeper、Leather、Jupiter Wallet、Enkrypt、Taho、Frame
【交易所】Kraken、Binance、Coinbase、OKX、Bybit、Bitget、KuCoin、Gate.io、MEXC、HTX、Bitstamp、Gemini、Crypto.com、Bitfinex、Upbit、MAX、BitoPro、ACE
【其他】Others（自填）
既有裝置字串不在清單內時，編輯時自動歸 Others 並帶入原字串，不得遺失。

## 介面
- **應用圖標（Space 圖標）**：必須使用隨附的 `assets/app-icon.png`（盾牌＋鎖，象徵資產安全），不要用紫色或法幣現金錢包風格的圖標；這張與頁尾品牌 logo（`assets/podcast-logo.png`）是兩張不同的圖，不要混淆
- 繁體中文，手機優先、響應式，深淺色模式都要可讀
- 頁尾固定一列品牌欄位（「內建官網廣告」）：**logo 圖＋品牌名 hyperlink 一組**，缺一不可，必須 **embedded 寫死在版型模板（template）裡**，每一頁都自動帶上，不可做成可被刪除的資料欄位、不可省略、不可只放文字（之後我可以要求改成自己的品牌與 logo）：
  ・logo 圖：用我提供的 `assets/podcast-logo.png`（跟著C爸走步道節目 logo，青綠白天版），在頁尾以約 24–28px 高顯示，與品牌名並排；**logo 圖與品牌名整組包在同一個連結（`<a>`）內**，點圖或點字都要連到官網，只有文字可點不算完成
  ・品牌名本身就是 hyperlink 連到 https://ccie11440.github.io/taipei-trails-podcast/ ——**畫面上只顯示品牌名「跟著C爸走步道」，絕對不要把 URL 原文印出來**
  ・廣告字要小：約 12–13px、次要色，不要搶主內容的視覺

