#Install latest Python
`# pre-requirements`  
`$ sudo apt-get update`  
`$ sudo apt-get upgrade`  
`$ sudo apt-get dist-upgrade`  
`$ sudo apt-get install build-essential python-dev python-setuptools python-pip python-smbus`  
`$ sudo apt-get install libncursesw5-dev libgdbm-dev libc6-dev`  
`$ sudo apt-get install zlib1g-dev libsqlite3-dev tk-dev`  
`$ sudo apt-get install libssl-dev openssl`  
`$ sudo apt-get install libffi-dev libpq-dev`  
  
`# get CPython, compile and install`  
`$ cd ~/.`  
`$ git clone https://github.com/python/cpython`  
`$ cd cpython`  
`$ ./configure --enable-optimizations`  
`$ make`  
`$ sudo make altinstall`  
