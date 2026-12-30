# lkco.online — общий сайт проектов LK

Главная страница всех проектов LikeKprojects: LikeEF, LikeVIR, LikeFrag, LK Калькулятор, LK Builder, LikeMIG.

- `index.html` — вся страница целиком (CSS и JS встроены, внешних зависимостей нет).
- `CNAME` — домен GitHub Pages: `lkco.online`.
- `.nojekyll` — отключён Jekyll, файлы раздаются как есть.

## Как обновить

1. Отредактировать `index.html` (описания, ссылки, кнопки).
2. Проверить: `multitool-node --skill websites site.cjs check index.html`.
3. Закоммитить и запушить в репозиторий `LikeKprojects/LikeKprojects.github.io` (ветка `main`).

## Публикация

Репозиторий: https://github.com/LikeKprojects/LikeKprojects.github.io
Сайт: https://lkco.online (DNS: A-записи 185.199.108–111.153, www CNAME → likekprojects.github.io).
