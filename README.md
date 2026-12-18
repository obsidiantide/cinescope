<div align="center">

<img src="public/favicon.svg" width="72" height="72" alt="CineScope" />

# CineScope

**Сайт сети кинотеатров с интерактивной 3D-схемой зала**

Афиша, расписание трёх кинотеатров, покупка билетов и выбор мест прямо в объёмной модели кинозала —
с возможностью заранее посмотреть, как будет виден экран с выбранного кресла.

[**Открыть демо**](https://cinescope-psi-seven.vercel.app)

[![CI](https://img.shields.io/github/actions/workflow/status/obsidiantide/cinescope/ci.yml?branch=main&style=flat-square&label=CI)](https://github.com/obsidiantide/cinescope/actions/workflows/ci.yml)
[![Release](https://img.shields.io/github/v/release/obsidiantide/cinescope?sort=semver&style=flat-square)](https://github.com/obsidiantide/cinescope/releases)
[![License: MIT](https://img.shields.io/badge/license-MIT-blue?style=flat-square)](LICENSE)
![React](https://img.shields.io/badge/React-19-61DAFB?style=flat-square&logo=react&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-7-3178C6?style=flat-square&logo=typescript&logoColor=white)
![Three.js](https://img.shields.io/badge/Three.js-r187-000000?style=flat-square&logo=threedotjs&logoColor=white)
![Vite](https://img.shields.io/badge/Vite-8-646CFF?style=flat-square&logo=vite&logoColor=white)
![Vercel](https://img.shields.io/badge/deployed%20on-Vercel-000000?style=flat-square&logo=vercel&logoColor=white)

<br />

<img src="docs/screenshots/1-afisha.png" alt="Главная страница" width="100%" />

</div>

---

## Возможности

### 3D-выбор мест

Главная часть проекта. Зал построен на Three.js и React Three Fiber и выглядит как настоящий кинотеатр:
ряды поднимаются амфитеатром, края рядов загнуты к экрану, а на изогнутом экране «идёт» выбранный фильм.

- Три типа мест с отдельными моделями и ценами: **стандарт**, **VIP-кресло**, **диван на двоих**.
- При наведении показываются ряд, место и цена; клик выбирает место, крестик в списке снимает выбор.
- Ракурсы **«Обзор»**, **«Сверху»** и **«От экрана»** с плавным перелётом камеры.
- **Вид с места** — при выборе кресла камера плавно перелетает к нему и показывает экран так, как его увидит зритель; можно осмотреться, а кнопка «Вернуться к залу» возвращает общий вид.
- Вращение, масштаб и тапы работают и на телефоне.

<table>
  <tr>
    <td width="50%"><img src="docs/screenshots/3-view-from-seat.png" alt="Вид с места" /></td>
    <td width="50%"><img src="docs/screenshots/7-top-view.png" alt="Вид сверху" /></td>
  </tr>
  <tr>
    <td align="center"><sub>Вид с выбранного места</sub></td>
    <td align="center"><sub>Схема зала сверху</sub></td>
  </tr>
  <tr>
    <td width="50%"><img src="docs/screenshots/4-from-screen.png" alt="Вид от экрана" /></td>
    <td width="50%"><img src="docs/screenshots/2-hall-3d.png" alt="Обзор зала" /></td>
  </tr>
  <tr>
    <td align="center"><sub>Вид от экрана</sub></td>
    <td align="center"><sub>Обзор зала и подсказка с ценой</sub></td>
  </tr>
</table>

### Афиша и расписание

- Сеть из трёх кинотеатров с залами IMAX, Dolby Atmos, Classic и Lounge.
- Баннер-слайдер с премьерами на главной.
- Сетка афиши: метка NEW, возрастной рейтинг, форматы (2D, 3D, IMAX, ATMOS) и языки сеансов с отметкой субтитров.
- Фильтры по дню (сегодня, завтра, другой день), кинотеатру и языку (AZ, RU, EN, TR). Фильтры хранятся в адресе страницы, поэтому подборкой можно поделиться ссылкой.
- Страница «Расписание» — таблица всех сеансов: фильм, время, кинотеатр, зал, формат, цена и кнопка покупки.
- Страница фильма с сеансами, сгруппированными по кинотеатрам и залам.
- Разделы «Кинотеатры», «Скоро в кино» и «Акции».

<table>
  <tr>
    <td width="50%"><img src="docs/screenshots/10-schedule.png" alt="Расписание" /></td>
    <td width="50%"><img src="docs/screenshots/9-movie.png" alt="Страница фильма" /></td>
  </tr>
  <tr>
    <td align="center"><sub>Расписание с фильтрами</sub></td>
    <td align="center"><sub>Страница фильма</sub></td>
  </tr>
  <tr>
    <td width="50%"><img src="docs/screenshots/11-cinemas.png" alt="Кинотеатры" /></td>
    <td width="50%"><img src="docs/screenshots/12-promo.png" alt="Акции" /></td>
  </tr>
  <tr>
    <td align="center"><sub>Кинотеатры сети</sub></td>
    <td align="center"><sub>Акции</sub></td>
  </tr>
</table>

### Покупка и билеты

- Места бронируются на 10 минут, таймер виден на странице оплаты.
- Телефон с выбором кода оператора, оплата банковской или клубной картой.
- Проверка номера банковской карты по алгоритму Луна и обработка отказа банка.
- Электронные билеты с QR-кодом, печать, раздел «Мои билеты» и возврат.
- Купленные места сразу становятся занятыми на схеме зала.

<table>
  <tr>
    <td width="50%"><img src="docs/screenshots/8-checkout.png" alt="Оплата" /></td>
    <td width="50%"><img src="docs/screenshots/5-tickets.png" alt="Билеты" /></td>
  </tr>
  <tr>
    <td align="center"><sub>Оформление заказа</sub></td>
    <td align="center"><sub>Электронные билеты</sub></td>
  </tr>
</table>

### Мобильная версия

<img src="docs/screenshots/6-mobile.png" alt="Мобильная версия" width="300" />

---

## Тестовая оплата

Оплата замокана, деньги не списываются.

| Номер карты | Результат |
|---|---|
| `4242 4242 4242 4242` | успешная оплата |
| `4000 0000 0002 0000` | отказ банка |

Срок действия и CVC — любые. Клубная карта — любые 10 цифр.

## Стек

| Слой | Технологии |
|---|---|
| Интерфейс | React 19, TypeScript, React Router, Vite |
| 3D | three.js, @react-three/fiber, @react-three/drei |
| Состояние | zustand (выбор мест), localStorage (заказы) |
| Прочее | qrcode.react |
| Хостинг | Vercel |

Постеры и изображение на экране зала генерируются из палитры фильма (SVG и canvas), поэтому проект
не зависит от сторонних картинок. Все фильмы в каталоге вымышленные.

## Архитектура

```
src/
├── api/          мок-API: фильмы, кинотеатры, сеансы, занятые места, покупка, заказы
├── lib/          форматирование, фильтры в URL, ГПСЧ
├── data/         фильмы, кинотеатры, залы, генератор расписания
├── three/        3D-сцена зала
│   ├── layout.ts         расчёт позиций рядов и кресел
│   ├── Seat.tsx          модель кресла и его состояния
│   ├── HallScene.tsx     сцена, свет, экран, камера и ракурсы
│   └── screenTexture.ts  изображение на экране
├── store/        zustand-стор выбранных мест
├── pages/        афиша, фильм, выбор мест, оплата, заказ, мои билеты
└── components/   постер, фильтры, бейджи, карточки, билет, layout
```

- Интерфейс обращается к данным только через `src/api`. Функции асинхронные и возвращают те же структуры,
  что вернул бы сервер, поэтому мок можно заменить на настоящий бэкенд без правок в UI.
- 3D-сцена загружается отдельным чанком только при переходе к выбору мест, главная страница остаётся лёгкой.
- Геометрии и материалы кресел создаются один раз и переиспользуются всеми местами зала.

## Запуск

```bash
npm install
npm run dev       # http://localhost:5173
npm run build     # production-сборка в dist/
npm run preview   # просмотр собранной версии
```

Каждый пуш в `main` автоматически деплоится на Vercel.

## Планы

- [ ] Бэкенд (NestJS или FastAPI + PostgreSQL) для фильмов, залов, сеансов и заказов
- [ ] Блокировка мест на время оплаты (Redis TTL) и обновление схемы зала в реальном времени через WebSocket
- [ ] Подключение платёжного шлюза и отправка билетов на e-mail
- [ ] Аккаунты пользователей и админ-панель для расписания и цен
- [ ] Трейлеры, отзывы, бар и комбо-наборы при покупке

## Лицензия

[MIT](LICENSE) © 2026 Muzaffar Nasirov
