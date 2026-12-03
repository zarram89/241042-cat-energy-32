# Навигация, сравнение и карта

[История](../README.md) · [Предыдущий этап](02-layout-and-assets.md) · [Следующий этап](04-release.md)

Страницам требовались мобильная навигация, сравнение двух фотографий и блок контактов с картой. В PR №15 эти элементы были реализованы поверх свёрстанных страниц.

## Меню

Мобильная кнопка меняет классы открытого и закрытого меню. Без JavaScript SCSS показывает ссылки на страницы. Имя кнопки задано скрытым текстом. В production на главной обнаружен конфликт с минифицированным скриптом слайдера. [Описание дефекта](../verification.md#мобильное-меню-на-главной) [Разметка](https://github.com/zarram89/241042-cat-energy-32/blob/d6e103c21a25bb504e2077d2a1d8274241bb7892/source/index.html#L37-L52) · [Скрипт](https://github.com/zarram89/241042-cat-energy-32/blob/d6e103c21a25bb504e2077d2a1d8274241bb7892/source/scripts/index.js) · [SCSS](https://github.com/zarram89/241042-cat-energy-32/blob/d6e103c21a25bb504e2077d2a1d8274241bb7892/source/styles/blocks/main-nav.scss)

## Сравнение

Скрипт обрабатывает перетаскивание мышью. Положение разделителя и области `clip-path` двух картинок обновляются вместе, изменение размера возвращает разделитель в центр. [Скрипт](https://github.com/zarram89/241042-cat-energy-32/blob/d6e103c21a25bb504e2077d2a1d8274241bb7892/source/scripts/slider.js)

## Карта

Страницы подключают Яндекс Карты 2.1 и статический фон карты с вариантами для трёх ширин. Скрипт добавляет метку и выбирает центр при первом запуске. [Интеграция](https://github.com/zarram89/241042-cat-energy-32/blob/d6e103c21a25bb504e2077d2a1d8274241bb7892/source/scripts/map.js) · [Фон](https://github.com/zarram89/241042-cat-energy-32/blob/d6e103c21a25bb504e2077d2a1d8274241bb7892/source/styles/blocks/map.scss)

В итоговом `source/scripts/slider.js` одно значение `newLeft` определяет позицию кнопки и края обеих фотографий.

```js
sliderButton.style.left = `${newLeft}px`;
sliderBefore.style.clipPath = `inset(0 ${sliderForm.offsetWidth - newLeft}px 0 0)`;
sliderAfter.style.clipPath = `inset(0 0 0 ${newLeft}px)`;
```

Навыки, которые показывает этап — DOM, обработка событий, условное отображение, CSS-обрезка, интеграция внешнего скрипта с визуальным fallback.

[PR №15](https://github.com/zarram89/241042-cat-energy-32/pull/15) · [Скрипты этого этапа](https://github.com/zarram89/241042-cat-energy-32/tree/6bc14e5cf2a0f2cd64e8f032e2918f6f1bd2cb74/source/scripts) · [Текущие результаты проверок](../verification.md)
