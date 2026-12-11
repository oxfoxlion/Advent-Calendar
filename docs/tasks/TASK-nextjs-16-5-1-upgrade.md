# TASK-nextjs-16-5-1-upgrade

## Feature

- Next.js 安全維護

## Repo

- frontend（Advent-Calendar）

## Goal

- 升級至 Next.js 16.5.1 並驗證正式建置。

## Files

- `package.json`
- `package-lock.json`
- `docs/tasks/TASK-nextjs-16-5-1-upgrade.md`

- `app/[slug]/page.tsx`
- `app/actions.ts`
- `app/page.tsx`
- `components/AdventGrid.tsx`
- `components/BackgroundDecoration.tsx`
- `components/DayEditor.tsx`
- `components/EditPageClient.tsx`
- `components/FloatingGuestbook.tsx`
- `lib/sdk/server.ts`

## Plan

1. 更新 Next.js、對應 ESLint 設定及鎖定檔。
2. 檢查相依套件與路由相容性，修正已確認的升級問題。
3. 以 Node.js 26 執行建置與 lint，回填驗證結果。

4. 修正升級前後的 lint 問題，保留表單、分享與互動行為。

## Result

- 已將 `next` 和 `eslint-config-next` 固定為 16.5.1，並更新 npm 鎖定檔。

- 修正媒體與表單的型別，以及打字動畫、背景裝飾、提醒和留言已讀狀態的更新方式。

## Validation

- Node.js 26.15.0 執行 `npm run build -- --webpack` 通過，包含 TypeScript 檢查及頁面產生。
- `npm run lint` 通過，0 個錯誤、4 個警告。
- 先前預設 Turbopack 建置受本機連接埠權限限制，正式部署仍待驗證。
- 版本宣告與鎖定檔一致，`git diff --check` 通過。

## Notes

- 12 月 15 日預告的資安修補公布後，需再核對官方版本。 [Next.js 官方預告](https://nextjs.org/blog/upcoming-nextjs-security-release-december-2026)
