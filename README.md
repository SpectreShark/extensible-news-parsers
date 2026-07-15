# Extensible News Parser Collection

Набор модулей для получения и нормализации публикаций из разных новостных источников.

## Возможности

- общий интерфейс парсера;
- HTTP-запросы и разбор HTML;
- извлечение JSON, встроенного в страницу;
- единая dataclass-модель публикации;
- отдельный модуль для каждого источника.

## Технологии

Python, Requests, Beautiful Soup, dataclasses, JSON.

## Структура

```text
app/parsing_modules/abs_module.py  общий интерфейс и модель
app/parsing_modules/pikabu.py      модуль источника Pikabu
app/main.py                        точка входа
```
