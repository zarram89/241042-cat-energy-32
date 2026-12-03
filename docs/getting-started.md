# Локальный запуск Cat Energy

[Проект](../README.md) · [Архитектура](architecture.md) · [Результаты проверок](verification.md)

Проверено с Node.js 20.18.1 и npm 10.8.2. Манифест оригинала допускает Node.js `^18.18 || ^20.9`. [`package.json`](https://github.com/zarram89/241042-cat-energy-32/blob/d6e103c21a25bb504e2077d2a1d8274241bb7892/package.json)

```sh
git clone https://github.com/zarram89/241042-cat-energy-32.git
cd 241042-cat-energy-32
git checkout d6e103c21a25bb504e2077d2a1d8274241bb7892
npm ci
npm start
```

Откройте локальный URL BrowserSync из терминала. Главная доступна в корне, каталог — по `catalog.html`. Для проверки production-артефакта используйте `npm run preview`. Команда собирает и обслуживает папку `build/`. Для сборки без сервера используйте `npm run build`.

```sh
npm run lint:spaces
npm run lint:html
npm run lint:bem
npm run lint:styles
npm run lint:scripts
```

`npm run lint` также обращается к внешнему W3C-валидатору. При недоступности сервиса HTML можно проверить локальным Nu Html Checker. Проверка подписки в рамках аудита ограничена встроенной валидацией поля. Для внешней карты нужен сетевой доступ к Яндекс Картам. [Результаты проверок](verification.md)
