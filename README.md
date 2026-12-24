# Рекомендации книг через gRPC и FastAPI

Учебная работа по практике «Protocol Buffers и gRPC». Marketplace показывает страницу с книгами и принимает HTTP-запросы. По общему контракту Protobuf он запрашивает рекомендации у отдельного gRPC-сервиса.

```text
Браузер или curl → HTTP/JSON → Marketplace :8000 → gRPC/Protobuf → Recommendations :50051
```

[Отчёт о развёртывании и проверке](REPORT.md)

## Запуск локально

Нужны Python 3.11+ и терминал macOS или Linux. Выполните в корне репозитория:

```bash
python3 -m venv .venv
source .venv/bin/activate
python -m pip install -r recommendations/requirements.txt -r marketplace/requirements.txt

for service in recommendations marketplace; do
  python -m grpc_tools.protoc -I protos \
    --python_out="$service" --pyi_out="$service" --grpc_python_out="$service" \
    protos/recommendations.proto
done
```

Запустите Recommendations в первом терминале из корня репозитория:

```bash
(cd recommendations && ../.venv/bin/python recommendations.py)
```

Запустите Marketplace во втором терминале:

```bash
(cd marketplace && RECOMMENDATIONS_HOST=127.0.0.1 ../.venv/bin/python \
  -m uvicorn marketplace:app --host 127.0.0.1 --port 8000)
```

Откройте [страницу с книгами](http://127.0.0.1:8000/) или [Swagger UI](http://127.0.0.1:8000/docs). Для запроса из терминала:

```bash
curl 'http://127.0.0.1:8000/api/v1/recommendations?user_id=1&category=science_fiction&max_results=2'
```

Пока оба сервиса запущены, выполните тесты из третьего терминала:

```bash
.venv/bin/python -m pytest -q recommendations
.venv/bin/python -m pytest -q marketplace
```

Остановите процессы клавишами Ctrl+C в терминалах, где они запущены.

## Запуск в Docker

Из корня репозитория:

```bash
docker compose up --build -d
docker compose ps
docker compose exec recommendations python -m pytest -q
docker compose exec marketplace python -m pytest -q
docker compose down
```

Перед интеграционными тестами дождитесь, пока запрос curl из предыдущего раздела вернёт книги. В контейнерах Marketplace обращается к `recommendations:50051` по внутренней сети Docker. На компьютере порт Marketplace доступен по адресу `127.0.0.1:8000`.

## Файлы проекта

- `protos/recommendations.proto` задаёт сообщения и метод `Recommend`.
- `recommendations/` содержит gRPC-сервис, его тесты и Dockerfile.
- `marketplace/` содержит FastAPI-приложение, интеграционные тесты и Dockerfile.
- `compose.yaml` описывает сборку образов, сеть и запуск обоих приложений.

Практика адаптирована из учебного ноутбука. [Пример «Protocol Buffers и gRPC на практике»](https://drive.google.com/file/d/1Jm3R78LdC6KRbwZVnBy9fzYP8_r6RchC/view?usp=sharing)
