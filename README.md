# 水餃中央廚房管理系統 - Vercel 展示版

這是可直接部署到 Vercel 的前端展示版，資料使用瀏覽器 localStorage 儲存。

## 部署方式

### 方法一：Vercel 網頁上傳
1. 將本資料夾上傳到 GitHub
2. 登入 https://vercel.com
3. Add New Project
4. Import Git Repository
5. Framework Preset 選 Other
6. Build Command 留空
7. Output Directory 留空或填 `.`
8. Deploy

### 方法二：Vercel CLI
```bash
npm i -g vercel
cd dumpling_vercel_demo
vercel
```

## 注意

這版適合展示流程：中央廚房、店面訂貨、銷售扣庫存、促銷、物流單號、操作紀錄。
正式多人版建議：Vercel 前端 + 後端 API + PostgreSQL / Supabase / Neon。
