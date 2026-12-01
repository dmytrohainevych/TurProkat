# TurProkat

Перезберіть production-стилі Tailwind після зміни utility-класів:

```sh
npx --yes tailwindcss@3.4.17 -c tailwind.config.js -i css/tailwind.input.css -o css/tailwind.css --minify
```

`vercel.json` задає security headers і CSP. Якщо змінюються inline-скрипти в `index.html`, оновіть їх SHA-256 хеші в CSP.

## Деплой через GitHub Actions

Workflow `.github/workflows/deploy.yml` перевіряє сайт, збирає Tailwind CSS і деплоїть production на Vercel після кожного push у `main`.

У GitHub репозиторії додайте Actions secrets:

- `VERCEL_TOKEN` — токен Vercel;
- `VERCEL_ORG_ID` і `VERCEL_PROJECT_ID` — ідентифікатори з `.vercel/project.json`, створеного командою `vercel link`.
