# Отчёт по ДЗ 5

Я выполнила задания на 8 баллов.

## 4. Готовый инструмент на localhost

Сначала я запустила сервер только с инструментом `ping` и проверила его через `curl`.

```
curl -sS -i -H 'Content-Type: application/json' -H 'Accept: application/json, text/event-stream' --data '{"jsonrpc": "2.0", "method": "initialize", "params": {"protocolVersion": "2025-11-25", "capabilities": {}, "clientInfo": {"name": "clubs-client", "version": "1.0"}}, "id": 1}' http://127.0.0.1:8000/mcp
```

```
HTTP/1.1 200 OK
server: uvicorn
content-type: application/json
content-length: 275

{"jsonrpc":"2.0","id":1,"result":{"capabilities":{"prompts":{"listChanged":false},"resources":{"listChanged":false,"subscribe":false},"tools":{"listChanged":false}},"protocolVersion":"2025-11-25","serverInfo":{"name":"Клубное расписание","version":"0.1.0"}}}
```

Сервер вернул версию 2025-11-25.

```
curl -sS -i -H 'Content-Type: application/json' -H 'Accept: application/json, text/event-stream' -H 'MCP-Protocol-Version: 2025-11-25' --data '{"jsonrpc": "2.0", "method": "notifications/initialized", "params": {}}' http://127.0.0.1:8000/mcp
```

```
HTTP/1.1 202 Accepted
server: uvicorn
content-type: application/json
content-length: 0
```

HTTP 202, тело ответа пустое. Это уведомление, поэтому id нет.

```
curl -sS -i -H 'Content-Type: application/json' -H 'Accept: application/json, text/event-stream' -H 'MCP-Protocol-Version: 2025-11-25' --data '{"jsonrpc": "2.0", "method": "tools/list", "params": {}, "id": 2}' http://127.0.0.1:8000/mcp
```

```
HTTP/1.1 200 OK
server: uvicorn
content-type: application/json
content-length: 334

{"jsonrpc":"2.0","id":2,"result":{"tools":[{"description":"Проверить связь с сервером","inputSchema":{"properties":{},"type":"object","title":"pingArguments"},"name":"ping","outputSchema":{"properties":{"result":{"title":"Result","type":"string"}},"required":["result"],"type":"object","title":"pingOutput"}}]}}
```

В `inputSchema` я увидела, что у `ping` нет обязательных полей, поэтому в `arguments` передала пустой объект `{}`.

```
curl -sS -i -H 'Content-Type: application/json' -H 'Accept: application/json, text/event-stream' -H 'MCP-Protocol-Version: 2025-11-25' --data '{"jsonrpc": "2.0", "method": "tools/call", "params": {"name": "ping", "arguments": {}}, "id": 3}' http://127.0.0.1:8000/mcp
```

```
HTTP/1.1 200 OK
server: uvicorn
content-type: application/json
content-length: 131

{"jsonrpc":"2.0","id":3,"result":{"content":[{"text":"pong","type":"text"}],"isError":false,"structuredContent":{"result":"pong"}}}
```

## 6. Поиск аудитории на localhost

Я написала функцию `lookup_club_room` и зарегистрировала её в `server.py`. Функция перебирает записи из `schedule.json` и возвращает аудиторию при точном совпадении `club_id`. Регистр важен, поэтому ORBIT и orbit различаются. Если совпадения нет, функция возвращает строку «Клуб не найден».

```
python -m unittest discover -s tests -v
test_all_clubs (test_lookup.LookupTests.test_all_clubs) ... ok
test_lookup_is_case_sensitive (test_lookup.LookupTests.test_lookup_is_case_sensitive) ... ok
test_unknown_club (test_lookup.LookupTests.test_unknown_club) ... ok
test_ping (test_ping.PingTests.test_ping) ... ok

----------------------------------------------------------------------
Ran 4 tests in 0.000s

OK
```

```
curl -sS -i -H 'Content-Type: application/json' -H 'Accept: application/json, text/event-stream' --data '{"jsonrpc": "2.0", "method": "initialize", "params": {"protocolVersion": "2025-11-25", "capabilities": {}, "clientInfo": {"name": "clubs-client", "version": "1.0"}}, "id": 1}' http://127.0.0.1:8000/mcp
```

```
HTTP/1.1 200 OK
server: uvicorn
content-type: application/json
content-length: 275

{"jsonrpc":"2.0","id":1,"result":{"capabilities":{"prompts":{"listChanged":false},"resources":{"listChanged":false,"subscribe":false},"tools":{"listChanged":false}},"protocolVersion":"2025-11-25","serverInfo":{"name":"Клубное расписание","version":"0.1.0"}}}
```

Сервер вернул версию 2025-11-25.

```
curl -sS -i -H 'Content-Type: application/json' -H 'Accept: application/json, text/event-stream' -H 'MCP-Protocol-Version: 2025-11-25' --data '{"jsonrpc": "2.0", "method": "notifications/initialized", "params": {}}' http://127.0.0.1:8000/mcp
```

```
HTTP/1.1 202 Accepted
server: uvicorn
content-type: application/json
content-length: 0
```

HTTP 202, тело ответа пустое. Это уведомление, поэтому id нет.

```
curl -sS -i -H 'Content-Type: application/json' -H 'Accept: application/json, text/event-stream' -H 'MCP-Protocol-Version: 2025-11-25' --data '{"jsonrpc": "2.0", "method": "tools/list", "params": {}, "id": 2}' http://127.0.0.1:8000/mcp
```

```
HTTP/1.1 200 OK
server: uvicorn
content-type: application/json
content-length: 767

{"jsonrpc":"2.0","id":2,"result":{"tools":[{"description":"Проверить связь с сервером","inputSchema":{"properties":{},"type":"object","title":"pingArguments"},"name":"ping","outputSchema":{"properties":{"result":{"title":"Result","type":"string"}},"required":["result"],"type":"object","title":"pingOutput"}},{"description":"Найти аудиторию клуба по точному идентификатору","inputSchema":{"properties":{"club_id":{"title":"Club Id","type":"string"}},"required":["club_id"],"type":"object","title":"lookup_club_roomArguments"},"name":"lookup_club_room","outputSchema":{"properties":{"result":{"title":"Result","type":"string"}},"required":["result"],"type":"object","title":"lookup_club_roomOutput"}}]}}
```

```
curl -sS -i -H 'Content-Type: application/json' -H 'Accept: application/json, text/event-stream' -H 'MCP-Protocol-Version: 2025-11-25' --data '{"jsonrpc": "2.0", "method": "tools/call", "params": {"name": "lookup_club_room", "arguments": {"club_id": "orbit"}}, "id": 3}' http://127.0.0.1:8000/mcp
```

```
HTTP/1.1 200 OK
server: uvicorn
content-type: application/json
content-length: 135

{"jsonrpc":"2.0","id":3,"result":{"content":[{"text":"Б-204","type":"text"}],"isError":false,"structuredContent":{"result":"Б-204"}}}
```

```
curl -sS -i -H 'Content-Type: application/json' -H 'Accept: application/json, text/event-stream' -H 'MCP-Protocol-Version: 2025-11-25' --data '{"jsonrpc": "2.0", "method": "tools/call", "params": {"name": "lookup_club_room", "arguments": {"club_id": "ORBIT"}}, "id": 4}' http://127.0.0.1:8000/mcp
```

```
HTTP/1.1 200 OK
server: uvicorn
content-type: application/json
content-length: 175

{"jsonrpc":"2.0","id":4,"result":{"content":[{"text":"Клуб не найден","type":"text"}],"isError":false,"structuredContent":{"result":"Клуб не найден"}}}
```

## 8. Docker на локальном Mac

Я перешла в папку `starter`, собрала образ и запустила контейнер на своём Mac. В контейнере сервер слушает все интерфейсы, а на Mac порт доступен только через 127.0.0.1.

```
FROM python:3.14-slim
WORKDIR /app

COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt

COPY server.py tools.py schedule.json ./
CMD ["python", "server.py", "--host", "0.0.0.0", "--port", "8000"]
```

```
docker build -t hw5-clubs .
docker run --rm -d --name hw5-clubs -p 127.0.0.1:8000:8000 hw5-clubs
```

```
docker ps --filter name=hw5-clubs
CONTAINER ID   IMAGE       COMMAND                  CREATED                  STATUS                  PORTS                      NAMES
8151e0163108   hw5-clubs   "python server.py --…"   Less than a second ago   Up Less than a second   127.0.0.1:8000->8000/tcp   hw5-clubs
```

```
curl -sS -i -H 'Content-Type: application/json' -H 'Accept: application/json, text/event-stream' --data '{"jsonrpc": "2.0", "method": "initialize", "params": {"protocolVersion": "2025-11-25", "capabilities": {}, "clientInfo": {"name": "clubs-client", "version": "1.0"}}, "id": 1}' http://127.0.0.1:8000/mcp
```

```
HTTP/1.1 200 OK
server: uvicorn
content-type: application/json
content-length: 275

{"jsonrpc":"2.0","id":1,"result":{"capabilities":{"prompts":{"listChanged":false},"resources":{"listChanged":false,"subscribe":false},"tools":{"listChanged":false}},"protocolVersion":"2025-11-25","serverInfo":{"name":"Клубное расписание","version":"0.1.0"}}}
```

Сервер вернул версию 2025-11-25.

```
curl -sS -i -H 'Content-Type: application/json' -H 'Accept: application/json, text/event-stream' -H 'MCP-Protocol-Version: 2025-11-25' --data '{"jsonrpc": "2.0", "method": "notifications/initialized", "params": {}}' http://127.0.0.1:8000/mcp
```

```
HTTP/1.1 202 Accepted
server: uvicorn
content-type: application/json
content-length: 0
```

HTTP 202, тело ответа пустое. Это уведомление, поэтому id нет.

```
curl -sS -i -H 'Content-Type: application/json' -H 'Accept: application/json, text/event-stream' -H 'MCP-Protocol-Version: 2025-11-25' --data '{"jsonrpc": "2.0", "method": "tools/list", "params": {}, "id": 2}' http://127.0.0.1:8000/mcp
```

```
HTTP/1.1 200 OK
server: uvicorn
content-type: application/json
content-length: 767

{"jsonrpc":"2.0","id":2,"result":{"tools":[{"description":"Проверить связь с сервером","inputSchema":{"properties":{},"type":"object","title":"pingArguments"},"name":"ping","outputSchema":{"properties":{"result":{"title":"Result","type":"string"}},"required":["result"],"type":"object","title":"pingOutput"}},{"description":"Найти аудиторию клуба по точному идентификатору","inputSchema":{"properties":{"club_id":{"title":"Club Id","type":"string"}},"required":["club_id"],"type":"object","title":"lookup_club_roomArguments"},"name":"lookup_club_room","outputSchema":{"properties":{"result":{"title":"Result","type":"string"}},"required":["result"],"type":"object","title":"lookup_club_roomOutput"}}]}}
```

```
curl -sS -i -H 'Content-Type: application/json' -H 'Accept: application/json, text/event-stream' -H 'MCP-Protocol-Version: 2025-11-25' --data '{"jsonrpc": "2.0", "method": "tools/call", "params": {"name": "lookup_club_room", "arguments": {"club_id": "orbit"}}, "id": 3}' http://127.0.0.1:8000/mcp
```

```
HTTP/1.1 200 OK
server: uvicorn
content-type: application/json
content-length: 135

{"jsonrpc":"2.0","id":3,"result":{"content":[{"text":"Б-204","type":"text"}],"isError":false,"structuredContent":{"result":"Б-204"}}}
```
