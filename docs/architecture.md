# Архитектура Cat Energy

[Проект](../README.md) · [История](README.md) · [Локальный запуск](getting-started.md) · [Проверки](verification.md)

Проект состоит из самостоятельных HTML-страниц с общим CSS. Браузер переходит между страницами по относительным ссылкам. Данные карточек и разделов заданы в разметке.

| Узел | Реализация |
| --- | --- |
| Главная | Первый экран, программы питания, преимущества, сравнение фотографий, контакты. [`source/index.html`](https://github.com/zarram89/241042-cat-energy-32/blob/d6e103c21a25bb504e2077d2a1d8274241bb7892/source/index.html) |
| Каталог | Карточки PRO и SLIM, дополнительные товары, форма подписки с нативной HTML-валидацией и заданным учебным echo endpoint. [`source/catalog.html`](https://github.com/zarram89/241042-cat-energy-32/blob/d6e103c21a25bb504e2077d2a1d8274241bb7892/source/catalog.html) |
| 404 | Отдельный HTML-файл. Особенность ссылки на главную при публикации в подпути отражена в проверках. [`source/404.html`](https://github.com/zarram89/241042-cat-energy-32/blob/d6e103c21a25bb504e2077d2a1d8274241bb7892/source/404.html) |
| Стили | Общий вход импортирует переменные, шрифты, вспомогательные правила и SCSS для БЭМ-блоков. [`source/styles/styles.scss`](https://github.com/zarram89/241042-cat-energy-32/blob/d6e103c21a25bb504e2077d2a1d8274241bb7892/source/styles/styles.scss) |
| Навигация | Кнопка управляет классами мобильного меню. Без JavaScript ссылки остаются доступны. [Конфликт production-скриптов](verification.md#мобильное-меню-на-главной) [`index.js`](https://github.com/zarram89/241042-cat-energy-32/blob/d6e103c21a25bb504e2077d2a1d8274241bb7892/source/scripts/index.js) · [`main-nav.scss`](https://github.com/zarram89/241042-cat-energy-32/blob/d6e103c21a25bb504e2077d2a1d8274241bb7892/source/styles/blocks/main-nav.scss) |
| Сравнение | Зажатие и перемещение мыши изменяют положение кнопки и `clip-path` двух фото. Событие resize возвращает разделитель в центр. [`slider.js`](https://github.com/zarram89/241042-cat-energy-32/blob/d6e103c21a25bb504e2077d2a1d8274241bb7892/source/scripts/slider.js) |
| Карта | Внешний скрипт Яндекс Карт рисует карту в `#ymap`. Размер и фоновый растр выбираются через SCSS. [`map.js`](https://github.com/zarram89/241042-cat-energy-32/blob/d6e103c21a25bb504e2077d2a1d8274241bb7892/source/scripts/map.js) · [`map.scss`](https://github.com/zarram89/241042-cat-energy-32/blob/d6e103c21a25bb504e2077d2a1d8274241bb7892/source/styles/blocks/map.scss) |

## Вёрстка и ресурсы

Планшетные правила начинаются с 768 px, десктопные — с 1440 px. В каталоге список переходит от вертикального расположения к сетке с двумя и четырьмя колонками. Для первого экрана и карточек используются `picture` и `srcset`. SCSS использует `image-set()` для фоновых изображений, в том числе карты. Шрифты Lato и Oswald поставляются локально. [Переменные](https://github.com/zarram89/241042-cat-energy-32/blob/d6e103c21a25bb504e2077d2a1d8274241bb7892/source/styles/common/variables.scss) · [Карточки](https://github.com/zarram89/241042-cat-energy-32/blob/d6e103c21a25bb504e2077d2a1d8274241bb7892/source/styles/blocks/cards.scss) · [Шрифты](https://github.com/zarram89/241042-cat-energy-32/blob/d6e103c21a25bb504e2077d2a1d8274241bb7892/source/styles/common/fonts.scss)

## Сборка и публикация

`buildProd` очищает `build/`, а затем параллельно минифицирует HTML, собирает Sass/PostCSS и JS через esbuild, создаёт SVG-спрайт и копирует ресурсы. `runDev` использует BrowserSync и отслеживает изменения. `optimizeRaster` и `optimizeVector` — отдельные задачи подготовки изображений. GitHub Actions публикует результат `build/` в существующую ветку `gh-pages`. [Gulp](https://github.com/zarram89/241042-cat-energy-32/blob/d6e103c21a25bb504e2077d2a1d8274241bb7892/gulpfile.js) · [Workflow](https://github.com/zarram89/241042-cat-energy-32/blob/d6e103c21a25bb504e2077d2a1d8274241bb7892/.github/workflows/gh-pages.yml)
