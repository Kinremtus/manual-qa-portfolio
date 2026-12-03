# Портфолио Manual QA

Практические работы по тестированию ПО: тестовая документация, баг-репорты и результаты прогонов.

## Обо мне

Начинающий Junior Manual QA. Практикуюсь на учебных стендах: функциональное и
исследовательское тестирование, тест-дизайн, оформление документации, баг-репорты
с доказательствами.

## Проекты

### SauceDemo

Функциональное и исследовательское тестирование демо-магазина
[https://www.saucedemo.com/](https://www.saucedemo.com/).

**Тестовые данные:** `standard_user` / `secret_sauce`, `problem_user` / `secret_sauce`.

| Документ | Что внутри | Статус | Ссылка |
|---|---|---|---|
| Чек-лист | 30 проверок по 5 блокам | Готово | [test-checklist.md](saucedemo/test-checklist.md) |
| Тест-кейсы | 6 кейсов с шагами и ожидаемым результатом | Готово | [test-cases.md](saucedemo/test-cases.md) |
| Результаты прогона | Таблица прогона и выводы | Готово | [test-results.md](saucedemo/test-results.md) |
| BUG-001 | Заказ с пустой корзиной | Open | [empty-cart-checkout.md](saucedemo/bug-reports/empty-cart-checkout.md) |
| BUG-002 | Подмена изображений товаров у `problem_user` | Open | [incorrect-product-images.md](saucedemo/bug-reports/incorrect-product-images.md) |

## Дефекты

| ID | Заголовок | Severity | Priority | Статус |
|---|---|---|---|---|
| BUG-001 | Заказ оформляется с пустой корзиной | Major | High | Open |
| BUG-002 | У `problem_user` все товары с одним изображением | Minor | Low | Open |

## Навыки

- Manual Testing, Functional Testing, Exploratory Testing
- Тест-дизайн: классы эквивалентности, граничные значения
- Тестовая документация: чек-лист, тест-кейс, баг-репорт, тест-план
- Тестирование веб-приложений: DevTools, HTTP, работа с формами
- Git и GitHub

## Инструменты

- DevTools (Zen Browser, движок Firefox)
- Git, GitHub
- Linux
- Markdown

## Структура репозитория

```
.
├── README.md
└── saucedemo/
    ├── test-checklist.md
    ├── test-cases.md
    ├── test-results.md
    └── bug-reports/
        ├── empty-cart-checkout.md
        └── incorrect-product-images.md
```
