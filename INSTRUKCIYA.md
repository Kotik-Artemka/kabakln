# Запуск и проверка заданий

## Запуск

```bash
cd ~/nginx
bash start.sh
```

## Команды для проверок

```bash
cd ~/nginx
c()    { curl --noproxy '*' --cacert conf/lab-server.crt -sS "$@"; }
sad()  { c --resolve sad.local:13141:127.0.0.1 "https://sad.local:13141$1" "${@:2}"; }
help_site() { c --resolve help.local:13141:127.0.0.1 "https://help.local:13141$1" "${@:2}"; }
exam() { c "https://127.0.0.1:13142$1" "${@:2}"; }
dj()   { c "https://127.0.0.1:13140$1" "${@:2}"; }
```

## 16.09 — виртуальные хосты

```bash
sad /; echo
help_site /; echo
c https://127.0.0.1:13141/; echo
```

Первый ответ — `I wanna cry and sleep`. Второй и третий — `I neeed heelp my lord`, так как `help.local` также настроен как хост по умолчанию.

### 22.09 — страницы и заголовки

```bash
sad /image/ -i
sad /images/ -i
sad /api/ -i
sad /profile/ -i
```

Галерея отдаёт `Our gallery`, `X-Location: images` и `Cache-Control: public, immutable`. У API ищи `It's API boy`, `X-API-Version`, `X-Location: api` и `no-store`. У профиля — `My profile`, `X-Location: /profile/index.html`, `Say-My-Name: Penzeva` и `private`.

### 24.09 — регулярные выражения

```bash
for path in /archive/2023/12 /archive/1999/04 /users/Elena_14 /img_0AbC1234.jpg /api/v99/test; do
    sad "$path"; echo
done
sad /archive/2023/13; echo
```

Первые пять запросов возвращают текст с `path matched`. Последний попадает на обычную HTML-страницу, потому что месяц 13 не подходит под регулярное выражение.

### 01.10 — проксирование путей и заголовков

```bash
sad /api/whoami; echo
sad /images/logo.png -i
sad /whoami; echo
sad /example; echo
```

У `/api/whoami` бэкенд получит путь `/whoami`. В JSON проверь `x_student_id: penzeva_ev`. У картинки проверь `Content-Type: image/svg+xml` и публичный `Cache-Control`. Прямой `/whoami` сохраняет путь и показывает переданные заголовки в `yourHeaders`. Для `/example` Nginx отдаёт HTML сам.

### 06.10 — балансировка least_conn

```bash
for i in $(seq 1 90); do sad /load/; echo; done | sort | uniq -c
```

В итоговой конфигурации ожидай примерно 75 ответов от `13144` и 15 от `13146`. Порт `13145` — резервный. Для демонстрации первой части убери слово `backup` у `13145` в блоке `upstream lesson_backends`, перезагрузи Nginx и повтори цикл. С тремя доступными серверами ориентир по весам 5:3:1 — 50, 30 и 10 ответов. После проверки верни `backup` и снова перезагрузи Nginx.

### 07.10 — TLS-сертификат

```bash
openssl x509 -in conf/lab-server.crt -noout -subject -dates -ext subjectAltName
sad / -i
```

В сертификате видны страна, организация, имя, даты и SAN. Запрос проходит с проверкой сертификата через `--cacert`.

### 08.10 — кэш, gzip, AIO и keep-alive

```bash
stamp=$(date +%s)
for path in "/api/whoami?demo=$stamp" "/api/missing?demo=$stamp"; do
    exam "$path" -i
    exam "$path" -i
done
exam /api/ -D - -o /dev/null -H 'Accept-Encoding: gzip'
grep -nE 'proxy_cache_valid|proxy_no_cache|500|gzip_comp_level|aio threads|keepalive_' conf/nginx.conf
```

Для каждого адреса ожидай `X-Cache-Status: MISS`, затем `HIT`. Ответы `200` кэшируются на 5 минут, `404` — на 30 секунд. Для `500` проверь директивы в конфиге. У учебного бэкенда нет маршрута, который специально возвращает `500`. У запроса с gzip проверь `Content-Encoding: gzip`. В конфиге также видны уровень сжатия 5, `aio threads`, тайм-аут 120 секунд и лимит 500 запросов на соединение.

### 13.10 — редиректы, rewrite и боты

```bash
sad /product/123 -i
sad /promo/summer -i
sad /api/users/123 -i
sad /landing -i -A Googlebot
sad /landing -i
```

Первый запрос отдаёт `301` на `/catalog/product/123`, второй — `302` на `https://promo.example.com/summer`. Третий возвращает `Всё хорошо` через внутренний rewrite. Для Googlebot ожидай `403`, для обычного клиента — `200`. Аналогично можно проверить `YandexBot` и `AhrefsBot`.

### 20.10 — два проекта Django через Gunicorn

```bash
dj /; echo
dj /me; echo
.venv/bin/python django/backend/manage.py check
.venv/bin/python django/frontend/manage.py check
```

Фронтенд отдаёт `Hello everyone` и `Пензева`. Он получает эти данные от DRF-бэкенда через порт `13143`.

Проверка Django Channels. В ответ должно прийти `Привет`:

```bash
.venv/bin/python - <<'PY'
import ssl
from websockets.sync.client import connect

tls = ssl.create_default_context(cafile="conf/lab-server.crt")
with connect("wss://127.0.0.1:13140/ws/", ssl=tls,
             origin="https://127.0.0.1:13140", proxy=None) as ws:
    ws.send("Привет")
    print(ws.recv(timeout=5))
PY
```

### 29.10 — HTTPS и настройки безопасности Django

```bash
dj / -i
grep -nE 'ALLOWED_HOSTS|CSRF_TRUSTED_ORIGINS|SECURE_PROXY_SSL_HEADER|SECURE_CROSS_ORIGIN_OPENER_POLICY'     django/{frontend/frontend,backend/backend}/settings.py
```

Проверь успешный HTTPS-ответ и заголовок `Cross-Origin-Opener-Policy: same-origin`. Команда показывает настройки разрешённых хостов и доверенных источников CSRF в обоих проектах.


## Полусеместровая

### 1. Статика

```bash
exam /; echo
```

### 2. Прокси API

```bash
exam /api/whoami; echo
```

### 3. Балансировка

```bash
for i in $(seq 1 90); do exam /load/; echo; done | sort | uniq -c
```

### 4. Кэш и gzip

```bash
stamp=$(date +%s)
for path in "/api/whoami?demo=$stamp" "/api/missing?demo=$stamp"; do
    exam "$path" -i
    exam "$path" -i
done
exam /api/ -D - -o /dev/null -H 'Accept-Encoding: gzip'
grep -nE 'proxy_cache_valid|proxy_no_cache|500|gzip_comp_level|aio threads|keepalive_' conf/nginx.conf
```

### 5. Редирект, Basic Auth и лимит

```bash
exam /old/ -i
exam /new/; echo
exam /admin/ -i
exam /admin/ -i -u admin:secret123

for i in $(seq 1 25); do
    exam /api/whoami -o /dev/null -w '%{http_code}\n' &
done
wait
```

### 6. Сертификат

```bash
openssl x509 -in conf/lab-server.crt -noout -dates -ext subjectAltName
exam / -i
```
