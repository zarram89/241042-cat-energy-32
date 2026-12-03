# Адаптивная графика и сетки

[История](../README.md) · [Предыдущий этап](01-markup.md) · [Следующий этап](03-interaction.md)

Иллюстрации и карточки должны сохранять читаемость на мобильном, планшете и широком экране. В истории графика, стили и сетки вводятся отдельными этапами.

## Растровая графика

PR №11 добавил адаптивные изображения, включая варианты для разной плотности пикселей. В финальном коде используются `<picture>`, WebP, исходный формат для fallback и пары 1x/2x. [PR №11](https://github.com/zarram89/241042-cat-energy-32/pull/11) · [Иллюстрация главной](https://github.com/zarram89/241042-cat-energy-32/blob/d6e103c21a25bb504e2077d2a1d8274241bb7892/source/index.html#L58-L75)

## Стили и SVG

PR №12 ввёл базовые SCSS-стили и стили блоков. PR №13 добавил векторную графику. Финальная сборка объединяет иконки из `source/icons/` в SVG-спрайт. [PR №12](https://github.com/zarram89/241042-cat-energy-32/pull/12) · [PR №13](https://github.com/zarram89/241042-cat-energy-32/pull/13) · [Gulp](https://github.com/zarram89/241042-cat-energy-32/blob/d6e103c21a25bb504e2077d2a1d8274241bb7892/gulpfile.js)

## Адаптивная сетка

PR №14 адаптировал блоки под доступную ширину. В финале основной список каталога переключается с вертикального размещения на две колонки с 768 px и четыре с 1440 px. [PR №14](https://github.com/zarram89/241042-cat-energy-32/pull/14) · [Сетка каталога](https://github.com/zarram89/241042-cat-energy-32/blob/d6e103c21a25bb504e2077d2a1d8274241bb7892/source/styles/blocks/cards.scss#L1-L21)

Итоговый SCSS в `source/styles/blocks/cards.scss` задаёт две ступени сетки внутри блока `.cards`.

```scss
@media (min-width: $tablet-width) {
  display: grid;
  grid-template-columns: repeat(2, 1fr);
  gap: 60px;
}

@media (min-width: $desktop-width) {
  grid-template-columns: repeat(4, 1fr);
  gap: 63px 80px;
}
```

Навыки, которые показывает этап — mobile-first, SCSS и БЭМ, CSS Grid, Flexbox, брейкпоинты, растровая и векторная графика.

[Каталог после PR №14](https://github.com/zarram89/241042-cat-energy-32/blob/43b1ac288246a1e86139fe67d8ca7314bad90903/source/catalog.html) · [Финальные переменные](https://github.com/zarram89/241042-cat-energy-32/blob/d6e103c21a25bb504e2077d2a1d8274241bb7892/source/styles/common/variables.scss) · [Финальные стили каталога](https://github.com/zarram89/241042-cat-energy-32/blob/d6e103c21a25bb504e2077d2a1d8274241bb7892/source/styles/blocks/cards.scss)
