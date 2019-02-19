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
sudo make altinstall
```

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
`openssl req -newkey rsa:2048 -sha256 -nodes -keyout private.key -x509 -days 3650 -out cert.pem`
Важно в секции Common name указать ip или домен сервера иначе ничего не выйдет

6. Кофигурируем nginx
`sudo vim /etc/nginx/sites-available/django_flood`

Пример конфига:
https://pastebin.com/QMCyviNM

создаем ln
`sudo ln -s /etc/nginx/sites-available/django_flood /etc/nginx/sites-enable/django_flood`
`sudo service nginx restart`

Шлем curl Telegram-у исходя из данного примера
`curl -F "url=https://<YOURDOMAIN.EXAMPLE>/it_robot/<TOKEN>" -F "certificate=@<YOURCERTIFICATE>.pem" https://api.telegram.org/bot<YOURTOKEN>/setWebhook`

Производим миграции
```
python manage.py makemigrations
python manage.py migrate
```
Запускаем сервер
`python manage.py runserver`