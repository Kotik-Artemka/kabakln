# Ручной запуск и проверка заданий

## Подготовка и запуск Nginx — один раз

Папка на сервере — `~/nginx`. Если старый Nginx ещё работает, сначала останови его со старым конфигом.

```bash
cd ~/nginx
mkdir -p logs temp www/site1/{html,images,api,profile} www/site2/html
```

Если учебный сертификат ещё не создан, выполни:

```bash
openssl req -x509 -newkey rsa:2048 -nodes -days 365 \
  -keyout conf/lab-server.key -out conf/lab-server.crt \
  -subj '/C=RU/O=Student Lab/CN=Elena Penzeva' \
  -addext 'subjectAltName=DNS:localhost,IP:127.0.0.1'
```

```bash
nginx -p ~/nginx/ -c conf/nginx.conf -t
nginx -p ~/nginx/ -c conf/nginx.conf
```

Для коротких проверок ниже используется `curl -k`. Проверка доверия к сертификату есть в задании 07.10.

## 16.09 — виртуальные хосты

Папка — `~/nginx`. После запуска Nginx:

```bash
curl -k https://127.0.0.1:13141/ -H 'Host: sad.local'
curl -k https://127.0.0.1:13141/ -H 'Host: help.local'
curl -k https://127.0.0.1:13141/
```

Первый ответ — `I wanna cry and sleep`. Два других — `I neeed heelp my lord`.

## 22.09 — страницы и заголовки

Папка — `~/nginx`. Достаточно запущенного Nginx.

```bash
curl -ki https://127.0.0.1:13141/image/ -H 'Host: sad.local'
curl -ki https://127.0.0.1:13141/api/ -H 'Host: sad.local'
curl -ki https://127.0.0.1:13141/profile/ -H 'Host: sad.local'
```

В ответах ищи `public, immutable`, `no-store` и `private` соответственно.

## 24.09 — регулярки

Папка — `~/nginx`. Достаточно запущенного Nginx.

```bash
curl -k https://127.0.0.1:13141/archive/2023/12 -H 'Host: sad.local'
curl -k https://127.0.0.1:13141/users/Elena_14 -H 'Host: sad.local'
curl -k https://127.0.0.1:13141/img_0AbC1234.jpg -H 'Host: sad.local'
curl -k https://127.0.0.1:13141/api/v99/test -H 'Host: sad.local'
curl -k https://127.0.0.1:13141/archive/2023/13 -H 'Host: sad.local'
```

Первые четыре запроса возвращают `path matched`, последний — обычную HTML-страницу.

## Ручной запуск Django — перед 01.10, 06.10, 08.10 и 20.10

Сначала из `~/nginx` один раз создай окружение и ключ Django. Если ключ уже есть, пропусти строку с `openssl rand`.

```bash
cd ~/nginx
python3 -m venv .venv
.venv/bin/pip install -r django/requirements.txt
umask 077
openssl rand -hex 32 > conf/lab-django.key
```

Запусти основной бэкенд из `~/nginx/django/backend`. Оставь эту SSH-сессию открытой.

```bash
cd ~/nginx/django/backend
~/nginx/.venv/bin/gunicorn -b 127.0.0.1:13143 -k uvicorn_worker.UvicornWorker backend.asgi:application
```

В другой SSH-сессии проверь бэкенд:

```bash
curl http://127.0.0.1:13143/
```

В ответе должно быть `Hello everyone`.

## 01.10 — проксирование

Папка — `~/nginx`. Нужны Nginx и основной бэкенд на `13143`.

```bash
curl -k https://127.0.0.1:13141/api/whoami -H 'Host: sad.local'
curl -ki https://127.0.0.1:13141/images/logo.png -H 'Host: sad.local'
curl -k https://127.0.0.1:13141/whoami -H 'Host: sad.local'
```

В первом ответе ищи `/whoami` и `penzeva_ev`. Во втором — `image/svg+xml`. В третьем — `yourHeaders`.

## 06.10 — балансировка

Папка для запуска — `~/nginx/django/backend`. Открой три SSH-сессии, выполни `cd ~/nginx/django/backend` в каждой и запусти по одной команде:

```bash
LAB_PORT=13144 ~/nginx/.venv/bin/gunicorn -b 127.0.0.1:13144 -k uvicorn_worker.UvicornWorker backend.asgi:application
LAB_PORT=13145 ~/nginx/.venv/bin/gunicorn -b 127.0.0.1:13145 -k uvicorn_worker.UvicornWorker backend.asgi:application
LAB_PORT=13146 ~/nginx/.venv/bin/gunicorn -b 127.0.0.1:13146 -k uvicorn_worker.UvicornWorker backend.asgi:application
```

Папка для проверки — `~/nginx`. В отдельной SSH-сессии:

```bash
for i in $(seq 1 90); do
    curl -ks https://127.0.0.1:13141/load/ -H 'Host: sad.local'
    echo
done | sort | uniq -c
```

Ожидай около 75 ответов от `13144` и 15 от `13146`. Порт `13145` резервный. Чтобы показать веса всех трёх серверов, временно убери `backup` у `13145` в блоке `lesson_backends` и повтори проверку. После демонстрации верни `backup`. После каждой правки выполни:

```bash
nginx -p ~/nginx/ -c conf/nginx.conf -t
nginx -p ~/nginx/ -c conf/nginx.conf -s reload
```

## 07.10 — сертификат

Папка — `~/nginx`. Сертификат создан при ручной подготовке Nginx.

```bash
openssl x509 -in conf/lab-server.crt -noout -subject -dates
curl --cacert conf/lab-server.crt https://127.0.0.1:13141/
```

Первая команда покажет имя и срок действия. Вторая должна вернуть страницу без ошибки сертификата.

## 08.10 — кэш и gzip

Папка — `~/nginx`. Нужны Nginx и основной бэкенд.

```bash
curl -ki 'https://127.0.0.1:13142/api/whoami?check=1'
curl -ki 'https://127.0.0.1:13142/api/whoami?check=1'
curl -ki 'https://127.0.0.1:13142/api/missing?check=1'
curl -ki 'https://127.0.0.1:13142/api/missing?check=1'
curl -ki --compressed https://127.0.0.1:13142/api/
```

На новом адресе ищи `MISS`, затем `HIT`. Если адрес уже проверяла, замени `check=1` на новое число в обеих командах пары. У gzip ищи `Content-Encoding: gzip`. AIO, keep-alive и запрет кэшировать `500` смотри в `conf/nginx.conf`.

## 13.10 — редиректы, rewrite и боты

Папка — `~/nginx`. Достаточно запущенного Nginx.

```bash
curl -ki https://127.0.0.1:13141/product/123 -H 'Host: sad.local'
curl -ki https://127.0.0.1:13141/promo/summer -H 'Host: sad.local'
curl -ki https://127.0.0.1:13141/api/users/123 -H 'Host: sad.local'
curl -ki https://127.0.0.1:13141/landing -H 'Host: sad.local' -A Googlebot
```

Ожидай `301`, `302`, текст `Всё хорошо` и `403` соответственно.

## 20.10 — Django-фронтенд

Папка для запуска — `~/nginx/django/frontend`. Основной бэкенд на `13143` должен работать. Открой отдельную SSH-сессию:

```bash
cd ~/nginx/django/frontend
~/nginx/.venv/bin/gunicorn -b 127.0.0.1:13147 frontend.wsgi:application
```

Папка для проверки — `~/nginx`. В другом терминале:

```bash
curl -k https://127.0.0.1:13140/
curl -k https://127.0.0.1:13140/me
curl -ki --http1.1 --max-time 2 https://127.0.0.1:13140/ws/ \
  -H 'Origin: https://127.0.0.1:13140' -H 'Connection: Upgrade' -H 'Upgrade: websocket' \
  -H 'Sec-WebSocket-Version: 13' -H 'Sec-WebSocket-Key: dGhlIHNhbXBsZSBub25jZQ=='
```

Ожидай `Hello everyone`, `Пензева` и `101 Switching Protocols`. Последний `curl` закроет WebSocket по тайм-ауту.

## 29.10 — HTTPS и настройки Django

Папка — `~/nginx`. Нужны Nginx, фронтенд и основной бэкенд.

```bash
curl -i --cacert conf/lab-server.crt https://127.0.0.1:13140/
grep -E 'ALLOWED_HOSTS|CSRF_TRUSTED_ORIGINS|SECURE_CROSS_ORIGIN_OPENER_POLICY' django/frontend/frontend/settings.py
grep -E 'ALLOWED_HOSTS|CSRF_TRUSTED_ORIGINS|SECURE_CROSS_ORIGIN_OPENER_POLICY' django/backend/backend/settings.py
```

У HTTPS-ответа ищи `Cross-Origin-Opener-Policy: same-origin`.

## Полусеместровая — 13142

Папка — `~/nginx`. Запусти Nginx, основной бэкенд и три экземпляра из 06.10. Если файла Basic Auth ещё нет, создай его:

```bash
printf 'admin:%s\n' "$(openssl passwd -apr1 secret123)" > conf/lab-admin.htpasswd
```

### 1–2. Статика и прокси

```bash
curl -k https://127.0.0.1:13142/
curl -k https://127.0.0.1:13142/api/whoami
```

Ожидай `Welcome to Exam` и JSON с путём `/api/whoami` и заголовками.

### 3. Балансировка

```bash
for i in $(seq 1 90); do
    curl -ks https://127.0.0.1:13142/load/
    echo
done | sort | uniq -c
```

Ожидай по 45 ответов от `13144` и `13145`. Для проверки резерва нажми Ctrl+C в сессиях этих двух Gunicorn и повтори один запрос к `/load/`. Должен ответить `13146`. Затем запусти оба процесса снова командами из 06.10.

### 4. Кэш и gzip

Повтори команды из 08.10.

### 5. Редирект, Basic Auth и лимит

```bash
curl -ki https://127.0.0.1:13142/old/
curl -k https://127.0.0.1:13142/new/
curl -ki https://127.0.0.1:13142/admin/
curl -ki -u admin:secret123 https://127.0.0.1:13142/admin/
```

Ожидай `301`, текст `You have reached the new page`, затем `401` и `200`.

```bash
for i in $(seq 1 25); do
    curl -ks -o /dev/null -w '%{http_code}\n' https://127.0.0.1:13142/api/whoami &
done
wait
```

Среди ответов должен появиться `429`.

### 6. TLS и SAN

```bash
openssl x509 -in conf/lab-server.crt -noout -dates -ext subjectAltName
curl --cacert conf/lab-server.crt https://127.0.0.1:13142/
```

В SAN ищи `DNS:localhost` и `IP Address:127.0.0.1`.

## Ручная остановка

Папка — `~/nginx`.

```bash
nginx -p ~/nginx/ -c conf/nginx.conf -s quit
```

В каждой SSH-сессии с Gunicorn нажми Ctrl+C.
