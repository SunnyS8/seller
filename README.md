# Seller Automation Kit

Демо-пакет сценариев автоматизации для продавцов (Ozon, Wildberries, Avito, VK, MAX) на n8n.

## Что внутри

- `index.html` — лендинг с описанием сценариев
- `workflows/` — экспортированные n8n-воркфлоу (JSON), готовые к импорту

## Сценарии

1. **Ozon/WB — мониторинг цен и остатков** (`01-ozon-monitoring-cen.json`)
2. **Ozon/WB — новые заказы и статусы** (`02-ozon-novye-zakazy.json`)
3. **Ozon/WB — отзывы, черновик ответа** (`03-ozon-otzyvy-chernovik-otveta.json`)
4. **Ozon/WB — финотчёт за период** (`04-ozon-finotchet.json`)
5. **Avito — сообщения и черновик ответа** (`05-avito-soobshcheniya-chernovik.json`)
6. **Авто/Avito — парсер цен конкурентов** (`06-avito-parser-cen-konkurentov.json`)
7. **VK/MAX/Telegram — уведомления о событиях** (`07-vk-max-uvedomleniya.json`)

## Как использовать

1. Установить n8n.
2. В n8n: **Workflows → Import from File** и выбрать нужный JSON.
3. Заменить узел `Code` (мок-данные) на реальный узел площадки (Ozon Seller / Wildberries / Avito / VK / MAX) и указать API-ключи.
4. Добавить узел вывода: Telegram / Google Sheets / почта.

## Примечание

Демо-воркфлоу работают на тестовых данных. Для боевого режима нужны API-ключи кабинета продавца.
