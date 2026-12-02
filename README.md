# Path параметры в API: учебный проект

Учебный репозиторий для практики работы с **path parameters** (параметрами пути) в REST API.
Каждый запрос проверяется вручную в Postman, результаты зафиксированы скриншотами.

## Что такое path parameter

**Path parameter** — часть URL, которая указывает на конкретный ресурс:

    https://swapi.dev/api/people/1/
                              ^^^^
                            id ресурса

В отличие от query-параметра (`?search=Luke`), path parameter — обязательная часть адреса,
а не опция запроса. В документации он записывается как `:id` или `{id}`.

## Стек

- Postman (запросы, тесты в табе Tests)
- SWAPI — публичный Star Wars API: https://swapi.dev/

## Как запустить

1. Склонируйте репозиторий или скачайте файлы.
2. Откройте Postman → Import → выберите `SWAPI.postman_collection.json`.
3. Откройте любой запрос — path variable `id` задаётся в разделе Params → Path Variables.
4. Нажмите Send — результат смотрите в Body и Test Results.

## Проверенные кейсы

| ID | Персонаж      | Особенность кейса                                  |
|----|---------------|----------------------------------------------------|
| 1  | Luke Skywalker| базовый позитивный кейс                            |
| 3  | R2-D2         | числовые поля = "n/a" (дроид) — проверка на тип    |
| 4  | Darth Vader   | проверка, что меняется только значение переменной  |

## Проверки (Tests)

- статус-код `200 OK`;
- поле `name` в ответе совпадает с ожидаемым;
- `url` в ответе содержит переданный `id`;
- скрипт вытаскивает связанные фильмы (`films`) и выводит их названия в Console.

## Выводы

- Path parameter меняет адрес запроса, а не его параметры — данные приходят в теле ответа,
  а не в Query Params.
- Значения вида "n/a" в числовых полях — важный кейс: валидация схемы не должна падать.
- Одного запроса с переменной достаточно, чтобы покрыть любое количество ресурсов.

## Скриншоты

https://github.com/AlexeyGamer/qa-swapi-path-params/blob/25fb3a24cf74791aa353624f1aad3dd163571b6f/path-variables-darthvader-console.png.png

https://github.com/AlexeyGamer/qa-swapi-path-params/blob/25fb3a24cf74791aa353624f1aad3dd163571b6f/path-variables-darthvader.png.png

https://github.com/AlexeyGamer/qa-swapi-path-params/blob/25fb3a24cf74791aa353624f1aad3dd163571b6f/path-variables-luke.png.png

https://github.com/AlexeyGamer/qa-swapi-path-params/blob/25fb3a24cf74791aa353624f1aad3dd163571b6f/path-variables-r2d2.png.png

https://github.com/AlexeyGamer/qa-swapi-path-params/blob/25fb3a24cf74791aa353624f1aad3dd163571b6f/people-search-luke-skywalker.png.png

https://github.com/AlexeyGamer/qa-swapi-path-params/blob/25fb3a24cf74791aa353624f1aad3dd163571b6f/swapi-docs-path-param.png.png

## Лицензия

MIT
