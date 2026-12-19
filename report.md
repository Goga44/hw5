# Отчет по ДЗ 5

Я нарешал на **6**

## 4. Готовый инструмент на localhost

- `initialize`:

```bash
curl -i -X POST http://127.0.0.1:8000/mcp \
  -H 'Content-Type: application/json' \
  -H 'Accept: application/json, text/event-stream' \
  --data '{"jsonrpc":"2.0","id":1,"method":"initialize","params":{"protocolVersion":"2025-11-25","capabilities":{},"clientInfo":{"name":"curl-client","version":"1.0"}}}'
```

Ответ: `HTTP/1.1 200 OK`. Сервер вернул `"protocolVersion":"2025-11-25"` и `serverInfo` `{"name":"Клубное расписание","version":"0.1.0"}`

- `notifications/initialized`:

```bash
curl -i -X POST http://127.0.0.1:8000/mcp \
  -H 'Content-Type: application/json' \
  -H 'Accept: application/json, text/event-stream' \
  -H 'MCP-Protocol-Version: 2025-11-25' \
  --data '{"jsonrpc":"2.0","method":"notifications/initialized"}'
```

Ответ: `HTTP/1.1 202 Accepted`, `content-length: 0`

- `tools/list`:

```bash
curl -i -X POST http://127.0.0.1:8000/mcp \
  -H 'Content-Type: application/json' \
  -H 'Accept: application/json, text/event-stream' \
  -H 'MCP-Protocol-Version: 2025-11-25' \
  --data '{"jsonrpc":"2.0","id":2,"method":"tools/list"}'
```

Ответ: `HTTP/1.1 200 OK`. В списке один инструмент `ping` с описанием «Проверить связь с сервером». В `inputSchema` поле `"properties": {}` пустое, `"required"` отсутствует

- `tools/call`:

```bash
curl -i -X POST http://127.0.0.1:8000/mcp \
  -H 'Content-Type: application/json' \
  -H 'Accept: application/json, text/event-stream' \
  -H 'MCP-Protocol-Version: 2025-11-25' \
  --data '{"jsonrpc":"2.0","id":3,"method":"tools/call","params":{"name":"ping","arguments":{}}}'
```

Ответ: `HTTP/1.1 200 OK`, результат `{"content":[{"text":"pong","type":"text"}],"isError":false,"structuredContent":{"result":"pong"}}`

- На что я посмотрел в `inputSchema`, чтобы выбрать аргументы:

В ответе `tools/list` у инструмента `ping` в `inputSchema` поле `"properties": {}` пустое, а `"required"` отсутствует. Значит, инструмент не принимает аргументов, поэтому в `tools/call` я передал пустой  `"arguments": {}`

## 6. Поиск аудитории на localhost

- Вывод тестов:

```text
test_all_clubs (test_lookup.LookupTests.test_all_clubs) ... ok
test_lookup_is_case_sensitive (test_lookup.LookupTests.test_lookup_is_case_sensitive) ... ok
test_unknown_club (test_lookup.LookupTests.test_unknown_club) ... ok
test_ping (test_ping.PingTests.test_ping) ... ok

----------------------------------------------------------------------
Ran 4 tests in 0.001s

OK
```

- Список инструментов после регистрации поиска:

В `tools/list` возвращаются два инструмента: `ping` (аргументов нет) и `lookup_club_room` (описание «Найти аудиторию клуба по точному идентификатору», в `inputSchema` обязательный аргумент `club_id` типа `string`, `"required":["club_id"]`)

- Мои вызовы для `orbit` и `ORBIT` и оба результата:

Вызов для `orbit`:

```bash
curl -i -X POST http://127.0.0.1:8000/mcp \
  -H 'Content-Type: application/json' \
  -H 'Accept: application/json, text/event-stream' \
  -H 'MCP-Protocol-Version: 2025-11-25' \
  --data '{"jsonrpc":"2.0","id":5,"method":"tools/call","params":{"name":"lookup_club_room","arguments":{"club_id":"orbit"}}}'
```

Результат: `HTTP/1.1 200 OK`, `{"content":[{"text":"Б-204","type":"text"}],"isError":false,"structuredContent":{"result":"Б-204"}}`

Вызов для `ORBIT`:

```bash
curl -i -X POST http://127.0.0.1:8000/mcp \
  -H 'Content-Type: application/json' \
  -H 'Accept: application/json, text/event-stream' \
  -H 'MCP-Protocol-Version: 2025-11-25' \
  --data '{"jsonrpc":"2.0","id":6,"method":"tools/call","params":{"name":"lookup_club_room","arguments":{"club_id":"ORBIT"}}}'
```

Результат: `HTTP/1.1 200 OK`, `{"content":[{"text":"Клуб не найден","type":"text"}],"isError":false,"structuredContent":{"result":"Клуб не найден"}}`

