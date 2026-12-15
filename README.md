# Маршрутизация Next.js

Учебный проект на App Router: статические страницы, динамические сегменты, `Link`, `layout.tsx` и `template.tsx`.

## Запуск

```bash
npm install
npm run dev
```

Откройте http://localhost:3000.

## Маршруты

| Адрес | Файл |
| --- | --- |
| `/` | `app/page.tsx` |
| `/about` | `app/about/page.tsx` |
| `/blog` | `app/blog/page.tsx` |
| `/blog/1` | `app/blog/[id]/page.tsx` |
| `/blog/1/comments/5` | `app/blog/[id]/comments/[commentId]/page.tsx` |
| `/courses` | `app/courses/page.tsx` |
| `/courses/1` | `app/courses/[id]/page.tsx` |
