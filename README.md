# Wellness &amp; Longevity Real Estate — Research Hub

Статический сайт-хаб с исследованиями по недвижимости (медтуризм, wellness, неожиданные концепции-дифференциаторы, база проектов, стратегия и юнит-экономика для Бали/Пхукета).

Главная страница — `index.html` с кнопками на каждое исследование.

## Как выложить на GitHub Pages

### Вариант A — через сайт GitHub (без командной строки)
1. Создай новый репозиторий на github.com (например `real-estate-research`), публичный.
2. На странице репозитория нажми **Add file → Upload files**.
3. Перетащи туда **всё содержимое этой папки `site/`** (все `.html`, `.xlsx`, этот README). Именно файлы, не саму папку.
4. Нажми **Commit changes**.
5. Открой **Settings → Pages**.
6. В разделе **Build and deployment → Source** выбери **Deploy from a branch**, ветка `main`, папка `/ (root)`. Сохрани.
7. Через 1–2 минуты сайт будет доступен по адресу:
   `https://<твой-логин>.github.io/<имя-репозитория>/`

### Вариант B — через командную строку
```bash
cd site
git init
git add .
git commit -m "Real estate research hub"
git branch -M main
git remote add origin https://github.com/<логин>/<репозиторий>.git
git push -u origin main
```
Затем включи Pages: **Settings → Pages → Deploy from a branch → main / root**.

## Состав

| Файл | Что это |
|------|---------|
| `index.html` | Главная страница с кнопками |
| `real-estate-cases-database.html` | Интерактивная база 136 проектов |
| `bali-phuket-strategy.html` | Шорт-лист + провалы + карта ниш |
| `unit-economics-bali-phuket.html` | Юнит-экономика 10 концепций (Бали vs Пхукет) |
| `wellness-real-estate-research.html` | Исследование Часть 1 |
| `wellness-real-estate-research-v2.html` | Исследование Часть 2 |
| `bali-phuket-differentiators-v3.html` | Исследование Часть 3 |
| `real-estate-cases-database.xlsx` | База в Excel (4 листа) |
| `unit-economics-bali-phuket.xlsx` | Юнит-экономика в Excel |

Все ссылки между страницами — относительные, поэтому сайт работает и локально (открыть `index.html` в браузере), и на любом статическом хостинге (GitHub Pages, Netlify, Vercel).
