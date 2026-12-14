# Публикация ToiletAnalytic на GitHub Pages

## Через сайт GitHub

1. Войдите в GitHub и нажмите **New repository**.
2. Назовите репозиторий `toiletanalytic-mvp`.
3. Выберите **Public**, если сайт должен открываться по публичной ссылке.
4. Нажмите **Create repository**.
5. Загрузите файлы и папку из архива: `index.html`, `assets/favicon.svg`, `README.md`, `MVP-паспорт.md`, `Публикация-на-GitHub-Pages.md`.
6. Откройте **Settings → Pages**.
7. В блоке **Build and deployment** выберите **Deploy from a branch**.
8. Выберите ветку **main** и папку **/(root)**, затем нажмите **Save**.
9. После публикации GitHub покажет ссылку в разделе Pages.

Адрес обычно имеет вид `https://ВАШ-ЛОГИН.github.io/toiletanalytic-mvp/`. Это шаблон: замените `ВАШ-ЛОГИН` на свой GitHub username.

## Через Git

После создания пустого репозитория выполните в папке проекта:

```bash
git init
git add .
git commit -m "Create ToiletAnalytic MVP landing page"
git branch -M main
git remote add origin https://github.com/ВАШ-ЛОГИН/toiletanalytic-mvp.git
git push -u origin main
```

Затем включите GitHub Pages по инструкции выше.

## Перед тем как делиться ссылкой

- Проверьте сайт на телефоне.
- Убедитесь, что все разделы открываются.
- Форма сейчас демонстрационная и не отправляет заявки.
- Не принимайте предоплату через эту учебную страницу.
- Не публикуйте реальные персональные или медицинские данные.
