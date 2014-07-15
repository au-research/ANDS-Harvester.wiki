install gcc for compiling Python from source
```
sudo yum install gcc
```
install lib_ssl open_ssl and open_ssl_dev before compiling python 
```
sudo yum install mod_ssl openssl openssl-devel
```
download Python 3.4
 ```
cd ~
wget https://www.python.org/ftp/python/3.4.0/Python-3.4.0.tgz
tar -xf Python-3.4.0.tgz
cd  Python-3.4.0
./configure
make 
make test (if you are not sure that it will build and install)
sudo make install
```

download pymysql
 ```
cd ~
wget https://pymysql.googlecode.com/files/PyMySQL3-0.4.tar.gz
tar -xf PyMySQL3-0.4.tar.gz
cd PyMySQL3-0.4
sudo /usr/local/bin/python3 setup.py install
```

Python3.4 is now installed correctly, you can test by running `/usr/local/bin/python3 --version`

