# 百歲人生相簿 Android App

輸入出生年月日、自拍或上傳照片，產生 0 到 100 歲每一年一張的照片牆，
可逐年滑動、播放一生動畫、下載或分享任一年齡的照片。

> 目前為示範版：年齡變化用濾鏡、色調、柔焦模擬，不是 AI 真實容貌推算。
> 正式版需串接 AI 生圖後端。照片只在裝置上處理、不上傳。

## 在 Mac 上編譯成 Android App

前置：Node.js、Android Studio。

```bash
cd life-album-app
npm install
npx cap add android
npx cap sync
npx cap open android
```

Android Studio 開啟後，手機開啟 USB 偵錯接上電腦，按 Run 即可安裝到手機。
要產生 APK：Android Studio 選單 Build > Build App Bundle(s) / APK(s) > Build APK(s)。

## 專案結構

- `www/index.html` — App 本體（單檔網頁，Capacitor 包裝成原生 App）
- `capacitor.config.ts` — App 名稱與 ID 設定
- `package.json` — Capacitor 依賴

## 之後串 AI 生圖

把 `www/index.html` 裡產生照片牆的濾鏡邏輯換成呼叫後端生圖 API：
上傳照片與目前年齡，後端逐年（或每 5 年）呼叫生圖模型回傳圖片網址，
前端時間軸與照片牆介面不需改。
