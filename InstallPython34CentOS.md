Install gcc for compiling Python from source
```
sudo yum install gcc
```
Install lib_ssl open_ssl and open_ssl_dev before compiling Python.
(If you already followed the instructions for installing
ANDS-Registry-Core, you will already have these installed.) 
```
sudo yum install mod_ssl openssl openssl-devel
```
download Python 3.4
 ```
cd ~
wget https://www.python.org/ftp/python/3.4.0/Python-3.4.0.tgz
tar zxf Python-3.4.0.tgz
cd Python-3.4.0
./configure
make 
make test (if you are not sure that it will build and install)
sudo make install
```

download pymysql
 ```
cd ~
wget https://pymysql.googlecode.com/files/PyMySQL3-0.4.tar.gz
tar zxf PyMySQL3-0.4.tar.gz
cd PyMySQL3-0.4
sudo /usr/local/bin/python3 setup.py install
```

Python3.4 is now installed correctly, you can test by running `/usr/local/bin/python3 --version`
