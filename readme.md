# 🧪 EC-Pay 串接模板 1

> **綠界金流串接練習模板** - 讓你專注於前端外皮設計，核心金流邏輯已幫你處理好！

![ECPay Template](https://img.shields.io/badge/ECPay-Template-00d4aa?style=for-the-badge)
![Node.js](https://img.shields.io/badge/Node.js-18+-339933?style=for-the-badge&logo=node.js&logoColor=white)
![Express](https://img.shields.io/badge/Express-4.x-000000?style=for-the-badge&logo=express&logoColor=white)

---

## 📋 專案簡介

這是一個 **綠界金流串接模板專案**，專為想要學習金流串接的開發者設計。

**核心功能已經完成**，包括：
- ✅ 綠界 SDK 整合
- ✅ 付款流程串接
- ✅ 交易驗證 (`CheckMacValue`)
- ✅ 回傳處理 (`ReturnURL` / `ClientBackURL`)

**你需要做的是**：
> 🎨 **自行設計前端頁面外皮！**

這個模板的目的是讓學員可以：
1. 專注於 **UI/UX 設計**，不用煩惱金流邏輯
2. 練習 **EJS 模板** 或替換成其他前端框架
3. 理解 **金流串接流程**，從簡單開始

---

## 📁 專案結構

```
├── public/
│   ├── index.html         # 🎨 首頁 (可自行修改外皮)
│   └── stylesheets/
├── views/
│   ├── checkout.ejs       # 🎨 付款頁面 (可自行修改外皮)
│   ├── return.ejs         # 🎨 交易完成頁 (可自行修改外皮)
│   ├── error.ejs          # 錯誤頁
│   └── index.ejs          # 首頁模板
├── routes/
│   └── index.js           # ⚙️ 金流核心邏輯 (已完成)
├── app.js                 # Express 設定
├── .env.sample            # 環境變數範本
└── package.json
```

### 🔧 可自行修改的檔案
| 檔案 | 說明 |
|------|------|
| `public/index.html` | 首頁，可自由設計版面、動畫、風格 |
| `views/checkout.ejs` | 付款確認頁，顯示訂單資訊與付款按鈕 |
| `views/return.ejs` | 交易完成後顯示的頁面 |

### ⚙️ 核心邏輯檔案 (已完成，可參考不需修改)
| 檔案 | 說明 |
|------|------|
| `routes/index.js` | 綠界 SDK 呼叫、CheckMacValue 驗證 |

---

## 🚀 快速開始

### 1. 安裝依賴

```bash
npm install
```

### 2. 設定環境變數

複製 `.env.sample` 為 `.env`：

```bash
cp .env.sample .env
```

編輯 `.env` 檔案 (測試用參數已預設)：

```env
# 綠界測試 API
ECPAY_URL=https://payment-stage.ecpay.com.tw/Cashier/AioCheckOut/V5
MERCHANTID=2000132
HASHKEY=5294y06JbISpM5x9
HASHIV=v77hoKGq4kWxNNIS
HOST=http://localhost:3000
```

> ⚠️ **正式環境請更換為你自己的商店代號與金鑰！**

### 3. 啟動專案

```bash
npm start
```

開啟瀏覽器前往 http://localhost:3000

---

## 📝 使用說明

### 付款流程

1. **首頁** (`/`) → 點擊「前往付款」
2. **付款頁** (`/checkout`) → 點擊付款按鈕，跳轉到綠界付款頁
3. **綠界付款** → 完成付款
4. **交易完成** (`/clientReturn`) → 顯示交易結果

### 修改訂單資訊

在 `routes/index.js` 中修改 `base_param`：

```javascript
let base_param = {
  MerchantTradeNo: TradeNo,
  MerchantTradeDate,
  TotalAmount: '100',           // 💰 修改金額
  TradeDesc: '測試交易描述',     // 📝 修改交易描述  
  ItemName: '測試商品等',        // 🛒 修改商品名稱
  ReturnURL: `${HOST}/return`,
  ClientBackURL: `${HOST}/clientReturn`,
};
```

---

## 🎨 外皮設計指南

這個模板使用了 **現代化的 Glassmorphism 設計風格**，你可以：

### 方向 1：修改現有樣式
直接編輯 `public/index.html` 和 `views/checkout.ejs` 中的 `<style>` 區塊。

### 方向 2：完全重寫
保留 EJS 變數 (`<%= title %>`, `<%- html %>`) ，其他全部砍掉重練！

### 方向 3：整合前端框架
把前端改成 React / Vue / 其他框架，只要確保：
- 付款按鈕觸發 `/checkout` 路由
- 正確顯示綠界回傳的表單 HTML

### 重要 EJS 變數說明
| 變數 | 說明 |
|------|------|
| `<%= title %>` | 頁面標題 |
| `<%- html %>` | 綠界回傳的付款表單 (必須保留！) |
| `<%= query.xxx %>` | 交易完成後的查詢參數 |

---

## ⚠️ 注意事項

- 🔴 **測試環境** 請使用預設的測試金鑰
- 🔴 **正式環境** 請至 [綠界商家後台](https://vendor.ecpay.com.tw/) 申請正式金鑰
- 🔴 `HOST` 環境變數需要是外網可連線的 URL (正式環境)
- 🔴 `.env` 檔案 **不要** 上傳到 GitHub！

---

## 🔗 相關資源

- [綠界官方 Node.js SDK](https://github.com/ECPay/ECPayAIO_Node.js)
- [綠界測試後台](https://vendor-stage.ecpay.com.tw/)
- [綠界 API 文件](https://developers.ecpay.com.tw/)
- 使用綠界提供的[測試信用卡卡號](https://developers.ecpay.com.tw/2856/)進行模擬支付。

---

## 📄 授權

MIT License - 歡迎自由使用與修改！

---

<p align="center">
  <strong>🚀 祝你設計出驚豔的金流頁面！</strong>
</p>
