Настроить вебхук - легкое дело.

Бот работает на Django, поэтому используется принцип MVC.

Как происходит доставка уведомлений:
1. Пользователь выполняет действие в боте
2. Updater получает информацию и передает информацию в Dispatcher
3. В Dispatcher мы регистрируем Handlers
4. В Handlers мы указываем функции
5. Функции принимают информацию из Updater, обрабатывают ее и выдают результат
6. Результат отправляется пользователю

в `bot/views.py` содержится код, который обрабатывает все входящие уведомления от серверов телеграма.
```
def webhooks(request, bot_token):
    try:
        upd = Update.de_json(ujson.loads(request.body.decode("utf-8")), bot)  #расшифровывем json, от телеграма
    except Exception as e:
        return JsonResponse({})
    dis.process_update(upd)  # обрабатываем запрос
    return JsonResponse({}, status=200)
```

Что бы Телегам мог доставлять нам уведломения, мы должны общаться с ним по защищенному протоколу.
Для этого нам потребуются сертификаты:

Заходим в папку проекта и генерируем приватный ключ следующей командой:
`$ openssl genrsa -out webhook_pkey.pem 2048`
После этого создаем сертификат:
`$ openssl req -new -x509 -days 3650 -key webhook_pkey.pem -out webhook_cert.pem`
**Важно!** все поля можно оставить пустыми, но в поле Common Name обязательно указать хост или ip сервера.

После выполнения этих действий в папке нашего проекта появятся 2 файла: webhook_pkey.pem и webhook_cert.pem

- Настраиваем nginx
переходит в директорию /etc/nginx/sites-available и создаем файл it_robot
```
upstream django {
    server 127.0.0.1:8000;
}

server {
    listen 80;
    listen 443 ssl;
    server_name ип сервера;
    ssl on;
    ssl_protocols SSLv3 TLSv1 TLSv1.1 TLSv1.2;
    ssl_certificate /home/tester/it_robot/webhook_cert.pem;
    ssl_certificate_key /home/tester/it_robot/webhook_pkey.pem;
    charset utf-8;

    location / {
        proxy_pass http://127.0.0.1:8000;
        proxy_set_header Host $server_name;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Protocol $scheme;
        proxy_redirect off;
    }
}
```

Рестарутем nginx `sudo service nginx restart`

- Договариваемся с серверами Telegram
Все подготовительные этапы завершены, осталось пообщаться с серварами Телеграма и вежливо их попросить о просьбе доставлять все уведомления на наш сервер. Все просто - открываем терминал и пишем:
`curl -F "url=https://<YOURDOMAIN.EXAMPLE>/it_robot/<TOKEN>" -F "certificate=@<YOURCERTIFICATE>.pem" https://api.telegram.org/bot<YOURTOKEN>/setWebhook`

Плов готов