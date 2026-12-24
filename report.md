# ДЗ 5. Аудитории клубов

Вероника Сизова, на 10 баллов

## 4. Готовый сервер

Изначально сервер отвечал только на `ping`. Для запуска откройте папку `starter`, активируйте виртуальное окружение с Python 3.14 и выполните обе команды.

```bash
python -m pip install -r requirements.txt
python server.py --host 127.0.0.1 --port 8000
```

Запросы отправлены из Git Bash во втором терминале.

### initialize

```bash
curl -sS http://127.0.0.1:8000/mcp \
  -H 'Content-Type: application/json' \
  -H 'Accept: application/json, text/event-stream' \
  -d '{"jsonrpc":"2.0","id":1,"method":"initialize","params":{"protocolVersion":"2025-11-25","capabilities":{},"clientInfo":{"name":"curl","version":"1.0"}}}'
```

```json
{
  "jsonrpc": "2.0",
  "id": 1,
  "result": {
    "capabilities": {
      "prompts": {"listChanged": false},
      "resources": {"listChanged": false, "subscribe": false},
      "tools": {"listChanged": false}
    },
    "protocolVersion": "2025-11-25",
    "serverInfo": {"name": "Клубное расписание", "version": "0.1.0"}
  }
}
```

Сервер подтвердил версию `2025-11-25`. Она же стоит в заголовке остальных запросов.

### notifications/initialized

```bash
curl -sS -i http://127.0.0.1:8000/mcp \
  -H 'Content-Type: application/json' \
  -H 'Accept: application/json, text/event-stream' \
  -H "MCP-Protocol-Version: 2025-11-25" \
  -d '{"jsonrpc":"2.0","method":"notifications/initialized"}'
```

```
HTTP/1.1 202 Accepted
content-length: 0
```

Уведомление отправлено без `id`. Статус 202 означает, что сервер его принял. Тело ответа пустое.

### tools/list

```bash
curl -sS http://127.0.0.1:8000/mcp \
  -H 'Content-Type: application/json' \
  -H 'Accept: application/json, text/event-stream' \
  -H "MCP-Protocol-Version: 2025-11-25" \
  -d '{"jsonrpc":"2.0","id":2,"method":"tools/list"}'
```

```json
{
  "jsonrpc": "2.0",
  "id": 2,
  "result": {
    "tools": [
      {
        "description": "Проверить связь с сервером",
        "inputSchema": {"properties": {}, "type": "object", "title": "pingArguments"},
        "name": "ping",
        "outputSchema": {
          "properties": {"result": {"title": "Result", "type": "string"}},
          "required": ["result"],
          "type": "object",
          "title": "pingOutput"
        }
      }
    ]
  }
}
```

В `inputSchema` у `ping` поле `properties` пустое, а `required` нет. Обязательных аргументов нет, поэтому подойдёт `"arguments": {}`.

### tools/call

```bash
curl -sS http://127.0.0.1:8000/mcp \
  -H 'Content-Type: application/json' \
  -H 'Accept: application/json, text/event-stream' \
  -H "MCP-Protocol-Version: 2025-11-25" \
  -d '{"jsonrpc":"2.0","id":3,"method":"tools/call","params":{"name":"ping","arguments":{}}}'
```

```json
{
  "jsonrpc": "2.0",
  "id": 3,
  "result": {
    "content": [{"text": "pong", "type": "text"}],
    "isError": false,
    "structuredContent": {"result": "pong"}
  }
}
```

## 6. Поиск аудитории

В [tools.py](starter/tools.py) функция сравнивает `club_id` с идентификатором каждого клуба из [расписания](starter/schedule.json). Если ни один не подошёл, после цикла она возвращает «Клуб не найден».

```
python -m unittest discover -s tests -v
test_all_clubs (test_lookup.LookupTests.test_all_clubs) ... ok
test_lookup_is_case_sensitive (test_lookup.LookupTests.test_lookup_is_case_sensitive) ... ok
test_unknown_club (test_lookup.LookupTests.test_unknown_club) ... ok
test_ping (test_ping.PingTests.test_ping) ... ok

----------------------------------------------------------------------
Ran 4 tests in 0.001s

OK
```

Тесты вызывают функцию напрямую. После регистрации поиска в [server.py](starter/server.py) и перезапуска сервера в ответе на `tools/list` есть оба инструмента.

```json
{
  "jsonrpc": "2.0",
  "id": 2,
  "result": {
    "tools": [
      {
        "description": "Проверить связь с сервером",
        "inputSchema": {"properties": {}, "type": "object", "title": "pingArguments"},
        "name": "ping",
        "outputSchema": {
          "properties": {"result": {"title": "Result", "type": "string"}},
          "required": ["result"],
          "type": "object",
          "title": "pingOutput"
        }
      },
      {
        "description": "Найти аудиторию клуба по точному идентификатору",
        "inputSchema": {
          "properties": {"club_id": {"title": "Club Id", "type": "string"}},
          "required": ["club_id"],
          "type": "object",
          "title": "lookup_club_roomArguments"
        },
        "name": "lookup_club_room",
        "outputSchema": {
          "properties": {"result": {"title": "Result", "type": "string"}},
          "required": ["result"],
          "type": "object",
          "title": "lookup_club_roomOutput"
        }
      }
    ]
  }
}
```

### Два вызова поиска

```bash
curl -sS http://127.0.0.1:8000/mcp \
  -H 'Content-Type: application/json' \
  -H 'Accept: application/json, text/event-stream' \
  -H "MCP-Protocol-Version: 2025-11-25" \
  -d '{"jsonrpc":"2.0","id":4,"method":"tools/call","params":{"name":"lookup_club_room","arguments":{"club_id":"orbit"}}}'
```

```json
{
  "jsonrpc": "2.0",
  "id": 4,
  "result": {
    "content": [{"text": "Б-204", "type": "text"}],
    "isError": false,
    "structuredContent": {"result": "Б-204"}
  }
}
```

```bash
curl -sS http://127.0.0.1:8000/mcp \
  -H 'Content-Type: application/json' \
  -H 'Accept: application/json, text/event-stream' \
  -H "MCP-Protocol-Version: 2025-11-25" \
  -d '{"jsonrpc":"2.0","id":5,"method":"tools/call","params":{"name":"lookup_club_room","arguments":{"club_id":"ORBIT"}}}'
```

```json
{
  "jsonrpc": "2.0",
  "id": 5,
  "result": {
    "content": [{"text": "Клуб не найден", "type": "text"}],
    "isError": false,
    "structuredContent": {"result": "Клуб не найден"}
  }
}
```

В расписании код записан как `orbit`. Для `ORBIT` совпадения нет, потому что регистр важен. Оба запроса обработаны без ошибки (`isError: false`).

## 8. Docker в Ubuntu

Docker запущен в Ubuntu 24.04 на локальной виртуальной машине WSL 2. Образ собран из папки `starter` по [Dockerfile](starter/Dockerfile).

```bash
docker build -t clubs-hw5 .
docker run -d --rm --name clubs-hw5 -p 127.0.0.1:8000:8000 clubs-hw5
```

Внутри контейнера сервер слушает `0.0.0.0:8000`, а снаружи порт доступен только на `127.0.0.1`.

[Вывод команд в Ubuntu](vm.txt). В одном сеансе видны контейнер в `docker ps`, оба инструмента в `tools/list` и ответ `Б-204` для `orbit`.

При повторной проверке после закрытия окна Ubuntu контейнер остановился раньше, чем загрузилась модель. Поэтому до конца диалога нужно оставить терминал Ubuntu открытым. Можно запустить в нём `docker wait clubs-hw5`, а после ответа в другом терминале Ubuntu выполнить `docker stop clubs-hw5`.

## 10. Вопрос ассистенту

Клиент Pydantic AI подключён к контейнеру по адресу `http://127.0.0.1:8000/mcp` через `MCPToolset`. Модель Qwen3.8 27B работает на том же ноутбуке в LM Studio под именем `clubs-local`.

Вопрос

> Собираюсь на первую встречу клуба с кодом orbit. В какую аудиторию идти?

Вызов инструмента

```text
lookup_club_room
{"club_id":"orbit"}
```

Результат из расписания

> Б-204

Ответ ассистента

> Вам нужно идти в аудиторию **Б-204**.

[Запись диалога из Pydantic AI](dialog.json). У вызова и результата один и тот же `tool_call_id`. Поле `provider_url` указывает на локальный адрес LM Studio.
