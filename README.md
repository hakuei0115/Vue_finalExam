# Vue_finalExam：線上待辦事項服務

參加六角學院 Vue 直播班後完成的最終作業，是一個含登入驗證的線上待辦事項（Todo）應用。

**線上展示：** https://hakuei0115.github.io/Vue_finalExam/

## 功能

- 使用者註冊與登入
- 登入狀態驗證與路由守衛（未登入無法進入待辦頁面）
- 待辦事項的新增、完成與刪除
- 「待完成／已完成」分頁切換
- 表單驗證與操作提示訊息

## 技術

- Vue 3、Vue Router
- Vite
- VeeValidate（表單驗證，含 i18n 規則）
- SweetAlert2（提示訊息）
- gh-pages（部署）

## 專案結構

```
src/
  views/        登入、註冊、待辦主畫面
  components/   待辦清單元件
  router/       路由與登入守衛
  utils/        API 請求與提示訊息工具
```

## 本機執行

```bash
npm install
npm run dev
```

其他指令：

```bash
npm run build    # 建置
npm run lint     # 檢查與修正程式碼風格
npm run deploy   # 建置並部署至 GitHub Pages
```

## 聲明

本專案的素材、畫面版型與後端 API 皆由**六角學院**提供，並非我個人原創設計。我的部分為依課程規格完成的前端功能實作。

> 注意：六角學院提供的後端 API 可能已下架，線上展示的登入與待辦功能因此可能無法正常運作。
