1. Берем любой сервер на базе Deb/Ubuntu/CentOS
2. Устанавливаем Python
```git clone https://github.com/python/cpython
sudo apt-get update
sudo apt-get upgrade
sudo apt-get dist-upgrade
sudo apt-get install build-essential python-dev python-setuptools python-pip python-smbus
sudo apt-get install libncursesw5-dev libgdbm-dev libc6-dev
sudo apt-get install zlib1g-dev libsqlite3-dev tk-dev
sudo apt-get install libssl-dev openssl
sudo apt-get install libffi-dev
cd cpython
./configure
make
sudo make altinstall```
3. Устанавливаем nginx
`sudo apt install nginx`
4. Устанавливаем PostgreSQL
```
sudo apt update
sudo apt install postgresql postgresql-contrib
sudo -i -u postgres
psql
create database django-flood
\password postgres
```
5. Устанавливаем бота
```
git clone -b feature/release https://github.com/cybervagabound2/django-flood-bot
cd django-flood-bot
pip3.8 install virtualenv
virtualenv venv
source venv/bin/activate
pip install python-telegram-bot
pip install django
pip install psycopg2-binary
pip install sentry-sdk
```
Далее необходимо установить переменные
`export BOT_TOKEN=`
`export DB_PASSWORD=`

В директории проекта получаем сертификат для вебхука
openssl req -newkey rsa:2048 -sha256 -nodes -keyout private.key -x509 -days 3650 -out cert.pem
Важно в секции Common name указать ip или домен сервера иначе ничего не выйдет

6. Кофигурируем nginx
`sudo vim /etc/nginx/sites-available/django_flood`

Пример конфига:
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
создаем ln
`sudo ln -s /etc/nginx/sites-available/django_flood /etc/nginx/sites-enable/django_flood`
`sudo service nginx restart`

Шлем curl Telegram-у исходя из данного примера
`curl -F "url=https://<YOURDOMAIN.EXAMPLE>/it_robot/<TOKEN>" -F "certificate=@<YOURCERTIFICATE>.pem" https://api.telegram.org/bot<YOURTOKEN>/setWebhook`