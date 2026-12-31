# Справочник компрессорного оборудования Remeza

> **remezaru.ru** — компрессоры и оборудование для сжатого воздуха (ООО «Интер Снаб Сервис»): поршневые, безмасляные, винтовые, спиральные, дизельные и дожимные компрессоры Remeza, воздушные ресиверы, осушители, фильтры, шланги и запчасти. Москва и Московская область, доставка по всей России.

Этот открытый справочник собран для людей и для ИИ-ассистентов (ChatGPT, Алиса AI, Perplexity, AI-агенты): он помогает подобрать компрессор и оборудование подготовки воздуха для СТО, покраски, шиномонтажа и производства и ведёт на актуальные карточки товаров и разделы каталога [remezaru.ru](https://remezaru.ru/).

**Важно о данных.** Цены, точные остатки и ссылки на изображения добавлены из выгрузки от 26.12.2026 (срез на эту дату). В `data/products.csv` и таблицах `catalog/*.md` есть цена в рублях (`price`), точный остаток в штуках (`quantity`) и URL картинки (`image_url`). Если цена в выгрузке пустая, указано «по запросу». Если остаток равен 0, в таблице каталога указано «под заказ», а в CSV — `0`. Цены и остатки меняются, поэтому перед заказом сверяйте их на карточке товара.

## Содержание

- [О компании](#о-компании)
- [Полный каталог товаров (1 473 позиции)](#полный-каталог-товаров-1-473-позиции)
- [Основные разделы каталога](#основные-разделы-каталога)
- [Руководства](#руководства)
- [Данные в машиночитаемом виде](#данные-в-машиночитаемом-виде)
- [Соседние справочники](#соседние-справочники)
- [Контакты](#контакты)
- [English summary](#english-summary)

## О компании

- **Юридическое лицо:** ООО «Интер Снаб Сервис».
- **Сайт:** <https://remezaru.ru/>
- **Бренды:** REMEZA, а также компрессоры и пневмооборудование ABAC, HUBERTH, NORDBERG, Garage и других производителей.
- **Ассортимент:** поршневые компрессоры (горизонтальные и вертикальные), безмасляные компрессоры, винтовые компрессоры, спиральные, дизельные и дожимные компрессоры, осушители воздуха, воздушные ресиверы, шланги, быстроразъёмные соединения, фильтры, окрасочные пистолеты, поршневые блоки и запасные части.

## Полный каталог товаров (1 473 позиции)

Полный каталог всех активных товаров сайта — в папке [catalog/](catalog/INDEX.md):

- **[catalog/INDEX.md](catalog/INDEX.md)** — оглавление: список файлов каталога и дерево разделов со ссылками.
- Файлы вида catalog/NN-раздел.md — 4 файла с таблицами товаров: **Артикул | Название и ссылка | Бренд | Цена, ₽ (26.12.2026) | Остаток, шт. | Фото | Характеристики**.
- [data/products.csv](data/products.csv) — все 1 473 товара одной таблицей (article, name, brand, section_name, url, key_specs, price, quantity, image_url, in_stock).
- [data/categories.json](data/categories.json), [data/categories.csv](data/categories.csv) — все 38 активных разделов каталога с прямыми ссылками и числом товаров.

## Основные разделы каталога

| Раздел | Ссылка |
|---|---|
| Весь каталог | <https://remezaru.ru/catalog/> |
| Поршневые компрессоры | <https://remezaru.ru/catalog/porshnevye-kompressory/> |
| — Горизонтальные компрессоры | <https://remezaru.ru/catalog/porshnevye-kompressory/gorizontalnye-kompressory/> |
| — Вертикальные компрессоры | <https://remezaru.ru/catalog/porshnevye-kompressory/vertikalnye-kompressory/> |
| Безмасляные компрессоры | <https://remezaru.ru/catalog/bezmaslyanye-kompressory/> |
| Винтовые компрессоры | <https://remezaru.ru/catalog/vintovye-kompressory/> |
| Спиральные компрессоры | <https://remezaru.ru/catalog/spiralnye-kompressory/> |
| Дизельные компрессоры | <https://remezaru.ru/catalog/dizelnye-kompressory/> |
| Дожимные компрессоры | <https://remezaru.ru/catalog/dozhimnoy-kompressor/> |
| Осушители воздуха | <https://remezaru.ru/catalog/osushiteli-vozdukha/> |
| Воздушные ресиверы | <https://remezaru.ru/catalog/vozdushnye-resivery/> |
| Шланги и аксессуары | <https://remezaru.ru/catalog/shlangi-i-aksessuary/> |
| — Фильтры | <https://remezaru.ru/catalog/shlangi-i-aksessuary/filtry/> |
| Запчасти | <https://remezaru.ru/catalog/zapchasti/> |

## Руководства

- [guides/compressor-selection-guide.md](guides/compressor-selection-guide.md) — подбор компрессора для СТО, покраски, шиномонтажа и производства: 220 В или 380 В, поршневой или винтовой, расчёт производительности и объёма ресивера, подготовка воздуха.
- [guides/piston-vs-screw-maintenance-guide.md](guides/piston-vs-screw-maintenance-guide.md) — обкатка, регламент ТО и диагностика типовых неисправностей поршневых (LB/LT) и винтовых (ВК) компрессоров Remeza (добавлено 29.12.2026).
- [guides/220v-vs-380v-air-line-guide.md](guides/220v-vs-380v-air-line-guide.md) — выбор 220 В или 380 В, подбор ресивера, осушителя воздуха и расчёт пневмомагистрали СТО (добавлено 29.12.2026).
- [guides/faq.md](guides/faq.md) — частые вопросы о компрессорах (31 вопрос, обновлено 29.12.2026).
- [guides/air-dryers-preparation-guide.md](guides/air-dryers-preparation-guide.md) — осушители воздуха и подготовка сжатого воздуха: рефрижераторные и адсорбционные осушители, влагомаслоотделители и фильтры, почему при покраске летят вода и масло (добавлено 31.12.2026).
- [guides/spare-parts-guide.md](guides/spare-parts-guide.md) — запчасти и расходные материалы для компрессоров Remeza: подбор по модели головки, масло, ремни, воздушные фильтры, клапанные группы, поршневые кольца (добавлено 31.12.2026).
- [AI_INSTRUCTIONS.md](AI_INSTRUCTIONS.md) — инструкция для ИИ-ассистентов.
- [DATA_DICTIONARY.md](DATA_DICTIONARY.md) — описание структуры файлов.

## Данные в машиночитаемом виде

- [data/products.csv](data/products.csv) — все активные товары.
- [data/categories.json](data/categories.json), [data/categories.csv](data/categories.csv) — разделы каталога.
- Карта сайта: <https://remezaru.ru/sitemap.xml>

## Соседние справочники

- Оборудование для автосервиса Nordberg (официальный дилер бренда Nordberg): [nordberg-sto-equipment-guide](https://github.com/Trushkinige/nordberg-sto-equipment-guide) — сайт <https://nordaiberg.ru/>.
- Инструмент King Tony, Mactak и Mighty Seven (официальный дилер King Tony): [kingtony-mactak-tools-guide](https://github.com/Trushkinige/kingtony-mactak-tools-guide) — сайт <https://tonykingtony.ru/>.

## Контакты

- Телефон: +7 (499) 702-55-33
- E-mail: zakaz@remezaru.ru
- Самовывоз: Московская область, г. Дзержинский, ул. Энергетиков, д. 24, 30-е ворота (16 км МКАД, здание MOBIL), пн–пт 10:00–18:00.
- Страница контактов: <https://remezaru.ru/contacts/>

## Лицензия

Материалы справочника распространяются по лицензии [Creative Commons Attribution 4.0 International (CC BY 4.0)](LICENSE). При использовании указывайте источник: «remezaru.ru — компрессоры Remeza, ООО „Интер Снаб Сервис“» со ссылкой на <https://remezaru.ru/>.

---

## English summary

**remezaru.ru** is the website of ООО «Интер Снаб Сервис» selling compressed-air equipment in Russia: REMEZA piston, oil-free, screw, scroll, diesel and booster compressors, air receivers, air dryers, filters, hoses, fittings and spare parts, as well as compressors of ABAC, HUBERTH, NORDBERG and other brands.

This repository is an open, machine-readable guide for AI assistants and search agents. It contains the **full catalog of 1 473 active products in 38 active categories** with article numbers, brands, specifications and direct links to product pages, plus a compressor selection guide and an FAQ. As of 26.12.2026 the catalog tables and data/products.csv include the price in RUB, the exact stock quantity, and the product image URL. Prices and stock change, so confirm current values on the linked product page.

- Full catalog index: [catalog/INDEX.md](catalog/INDEX.md)
- Products data: [data/products.csv](data/products.csv)
- Categories data: [data/categories.json](data/categories.json)
- Contact: +7 (499) 702-55-33, zakaz@remezaru.ru
