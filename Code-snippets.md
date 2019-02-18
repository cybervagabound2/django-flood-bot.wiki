## Install latest Python  
pre-requirements  
`$ sudo apt-get update`  
`$ sudo apt-get upgrade`  
`$ sudo apt-get dist-upgrade`  
`$ sudo apt-get install build-essential python-dev python-setuptools python-pip python-smbus`  
`$ sudo apt-get install libncursesw5-dev libgdbm-dev libc6-dev`  
`$ sudo apt-get install zlib1g-dev libsqlite3-dev tk-dev`  
`$ sudo apt-get install libssl-dev openssl`  
`$ sudo apt-get install libffi-dev libpq-dev`  
  
get CPython, compile and install  
`$ cd ~/.`  
`$ git clone https://github.com/python/cpython`  
`$ cd cpython`  
`$ ./configure --enable-optimizations`  
`$ make`  
`$ sudo make altinstall`  

## Base nginx config  
`upstream django {`  
    `server 127.0.0.1:8000;`  
`}`  
  
`server {`  
    `listen 80;`  
    `listen 443 ssl;`  
    `server_name $host_ip;`  
    `ssl on;`  
    `ssl_protocols SSLv3 TLSv1 TLSv1.1 TLSv1.2;`  
    `ssl_certificate /path/to/webhook_cert.pem;`  
    `ssl_certificate_key /path/to/webhook_pkey.pem;`  
    `charset utf-8;`  
  
    `location / {`  
        `proxy_pass http://127.0.0.1:8000;`  
        `proxy_set_header Host $server_name;`  
        `proxy_set_header X-Real-IP $remote_addr;`  
        `proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;`  
        `proxy_set_header X-Forwarded-Protocol $scheme;`  
        `proxy_redirect off;`  
    `}`  
`}`  


