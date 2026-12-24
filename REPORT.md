# Отчёт о практической работе

**Тема** — локальное развёртывание книжного сервиса на gRPC и FastAPI.

## Среда и адаптация примера

Проверка выполнена на macOS ARM64 с Python 3.14.6, gRPC 1.86.1 и Protobuf 7.37.1. Зависимости установлены в виртуальное окружение. Вызовы `%pip` и `!python` из ноутбука заменены командами терминала, а ячейки `%%writefile` сохранены отдельными файлами. В примере с `Timestamp` текущая версия Protobuf вернула `TypeError` при присваивании поля целиком. Для продолжения демонстрации обработан и этот тип ошибки. Рабочий способ заполнения поля — вызов `CopyFrom()`.

Порядок запуска и команды генерации находятся в [README](README.md). Методичка доступна по ссылке. [Исходный ноутбук](https://drive.google.com/file/d/1Jm3R78LdC6KRbwZVnBy9fzYP8_r6RchC/view?usp=sharing)

## Проверки из ноутбука

| Опыт | Результат локального запуска |
| --- | --- |
| Сериализация сообщения | Книга `Solaris` после разбора совпала с исходным объектом. Размер сообщения составил 100 байт, JSON — 243 байта. |
| Каталог из 1000 книг | Protobuf занял 49 566 байт, JSON — 152 597 байт. |
| Кодирование и версии схемы | Число 150 в первом поле закодировалось байтами `08 96 01`. Старая схема прочитала сообщение новой и сохранила неизвестное поле `email` при повторной сериализации. |
| Greeter | Клиент получил ответы обоих методов приветствия и вызвал новый метод после генерации кода и перезапуска сервера. |
| Три вида потоков | Сервер отправил обратный отсчёт от 5 до 0. Сервер посчитал сумму четырёх чисел в клиентском потоке. В двунаправленном потоке получены средние 10, 15, 20 и 25. |
| LibraryService | Проверены метаданные ответа, асинхронный клиент и статусы `NOT_FOUND`, `INVALID_ARGUMENT`, `UNAUTHENTICATED` и `DEADLINE_EXCEEDED`. С достаточным дедлайном отчёт вернул 4 книги. |

## Локальное развёртывание

1. Создано окружение `.venv` и установлены зависимости обоих сервисов.
2. Из `protos/recommendations.proto` для каждого сервиса сгенерированы модули сообщений `recommendations_pb2.py`, заглушки gRPC `recommendations_pb2_grpc.py` и файл типов `recommendations_pb2.pyi`.
3. Recommendations запущен на порту 50051. Затем Marketplace запущен на порту 8000 и подключён к Recommendations по адресу `127.0.0.1:50051`.
4. Проверены HTTP-запросы и выполнены тесты обоих сервисов.

Запрос на две книги категории `science_fiction`:

```bash
curl -i 'http://127.0.0.1:8000/api/v1/recommendations?user_id=1&category=science_fiction&max_results=2'
```

Ответ из проверочного запуска:

```http
HTTP/1.1 200 OK
content-type: application/json

[{"id":8,"title":"Solaris"},{"id":5,"title":"The Hitchhiker's Guide to the Galaxy"}]
```

Книги выбираются случайно, поэтому их состав и порядок могут отличаться при повторном запросе.

| Запрос или действие | Результат |
| --- | --- |
| `GET /` | `200 OK`, HTML со списком из трёх книг |
| `GET /docs` | `200 OK`, документация Swagger UI |
| `GET /api/v1/recommendations?user_id=1&max_results=50` | `422`, предел для `max_results` — 10 |
| `GET /api/v1/recommendations?user_id=1` после остановки Recommendations | `503`, ответ `{"detail":"Recommendations service is unavailable"}` |

Вывод тестов:

```text
Recommendations: 5 passed
Marketplace:     2 passed
```

## Проверка в Docker

Оба образа собраны из Dockerfile на базе `python:3.12-slim`. Контейнеры запущены локально через Colima с Docker Engine 28.4.0 и Docker Compose 5.8.1. В образах генерация выполняется из того же файла `.proto`.

```bash
docker compose up --build -d
docker compose ps
docker compose exec recommendations python -m pytest -q
docker compose exec marketplace python -m pytest -q
```

`docker compose ps` показал оба активных сервиса. Marketplace был доступен по адресу `127.0.0.1:8000`. Запрос с `category=science_fiction&max_results=2` вернул `200 OK` и две книги:

```json
[{"id":8,"title":"Solaris"},{"id":6,"title":"Ender's Game"}]
```

В контейнерах также прошли 5 тестов Recommendations и 2 теста Marketplace. После `docker compose stop recommendations` тот же API вернул `503 Service Unavailable`. Затем контейнеры и сеть остановлены командой `docker compose down`.

Отдельно проверен ручной запуск через `docker run`: оба контейнера подключены к общей сети, а hostname gRPC-сервиса задан в `RECOMMENDATIONS_HOST`. Запрос к Marketplace вернул `200 OK` и две рекомендации.
