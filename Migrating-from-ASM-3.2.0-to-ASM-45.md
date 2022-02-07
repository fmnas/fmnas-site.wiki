Check logs with `journalctl -u sheltermanager3 -b`

After each step, log into ASM to update the database.

## Installing ASM 3.2.0 (2/27/13)
```shell
sudo apt install menu python2 python-pil python-pip python-minimal python-mysqldb mariadb-server
sudo mysql_secure_installation
sudo mysql
  CREATE DATABASE asm;
  CREATE USER 'asm'@'localhost' IDENTIFIED BY '<password>';
  GRANT ALL PRIVILEGES ON asm.* to 'asm'@'localhost';
  exit
mysql -u asm -p asm < asm-dump.sql
sudo dpkg -i --ignore-depends=python-webpy --ignore-depends=python-imaging sheltermanager3_3.2.0_all.deb
sudo pip install Pillow==5.4.1 web.py==0.37
sed -i "s/import ExifTags/from PIL import ExifTags/;s/import Image/from PIL import Image/" /usr/lib/sheltermanager3/media.py
sudo sed -i "s/5000/80/" /etc/init.d/sheltermanager3
sudo systemctl daemon-reload
sudo service sheltermanager3 start
```

## Updating to ASM 3.2.1 (4/22/13)
```
sudo service sheltermanager3 stop
sudo dpkg -i --ignore-depends=python-webpy --ignore-depends=python-imaging sheltermanager3_3.2.1_all.deb
sed -i "s/import ExifTags/from PIL import ExifTags/;s/import Image/from PIL import Image/" /usr/lib/sheltermanager3/media.py
sudo sed -i "s/5000/80/" /etc/init.d/sheltermanager3
sudo systemctl daemon-reload
sudo service sheltermanager3 start
```

Note that with this version you have to go to /login to login, otherwise you get an exception.

## Updating to ASM 3.2.2.1 (9/2/13)
```shell
sudo service sheltermanager3 stop
sudo dpkg -i --ignore-depends=python-webpy --ignore-depends=python-imaging sheltermanager3_3.2.2.1_all.deb
sudo sed -i "s/5000/80/" /etc/init.d/sheltermanager3
sudo systemctl daemon-reload
sudo service sheltermanager3 start
```

## Updating to ASM 3.3.0 (12/17/13)
```shell
sudo service sheltermanager3 stop
sudo dpkg -i --ignore-depends=python-webpy --ignore-depends=python-imaging sheltermanager3_3.3.0_all.deb
sudo sed -i "s/5000/80/" /etc/init.d/sheltermanager3
sudo systemctl daemon-reload
sudo service sheltermanager3 start
```

Note that with this version you have to go to /login to login, otherwise you get an exception.

## Updating to ASM 35 (12/8/14)
At this step, I ran into a MySQL error after the update on the live server but not locally. I'm not sure what the difference in the environments was; I got around this by dumping the ASM 3.3.0 db from the server, running the above steps on a fresh local Debian install, upgrading it to ASM 35, dumping the resulting database, and uploading the ASM 35 db to the server.

```shell
sudo service sheltermanager3 stop
sudo dpkg -i --ignore-depends=python-webpy --ignore-depends=python-imaging sheltermanager3_35_all.deb
sudo sed -i "s/5000/80/" /etc/init.d/sheltermanager3
sudo systemctl daemon-reload
sudo service sheltermanager3 start
```

## Updating to ASM 36 (4/11/15)
```shell
sudo service sheltermanager3 stop
sudo dpkg -i --ignore-depends=python-webpy --ignore-depends=python-imaging sheltermanager3_36_all.deb
sudo sed -i "s/5000/80/;s/nobody/root/" /etc/systemd/system/sheltermanager3.service
sudo systemctl daemon-reload
sudo pip install urllib3==1.18.1 requests==2.11.1
sudo service sheltermanager3 start
```

Note that with this version you have to go to /login to login, otherwise you get an exception.

## Updating to ASM 39 (10/7/16)
```shell
sudo service sheltermanager3 stop
sudo dpkg -i --ignore-depends=python-webpy --ignore-depends=python-imaging sheltermanager3_39_all.deb
sudo sed -i "s/5000/80/;s/www-data/root/" /etc/systemd/system/sheltermanager3.service
sudo systemctl daemon-reload
sudo pip install web.py==0.38
sudo service sheltermanager3 start
```

## Updating to ASM 40 (2/2/18)
```shell
sudo service sheltermanager3 stop
sudo apt --fix-broken install
sudo apt install python-memcache python-psycopg2
sudo dpkg -i --ignore-depends=python-webpy --ignore-depends=python-imaging sheltermanager3_40_all.deb
sudo sed -i "s/5000/80/;s/www-data/root/" /etc/systemd/system/sheltermanager3.service
sudo systemctl daemon-reload
nano /usr/lib/sheltermanager3/sitedefs.py
sudo service sheltermanager3 restart
```

## Updating to ASM 42 (6/3/19)

```shell
sudo service sheltermanager3 stop
sudo apt --fix-broken install
sudo apt install memcached
sudo dpkg -i --ignore-depends=python-webpy --ignore-depends=python-pil sheltermanager3_42_all.deb
sudo sed -i "s/5000/80/;s/www-data/root/" /etc/systemd/system/sheltermanager3.service
sudo systemctl daemon-reload
nano /etc/asm3.conf
sudo service sheltermanager3 restart
```

## Updating to ASM 43 (4/6/20)

```shell
sudo service sheltermanager3 stop
sudo apt --fix-broken install
sudo apt install ./sheltermanager3_43_all.deb
sudo apt install apache2 libapache2-mod-wsgi-py3
cat <<EOF | sudo tee /etc/apache2/sites-available/asm3.conf
WSGIScriptAlias / /usr/lib/sheltermanager3/code.py/
Alias /static /usr/lib/sheltermanager3/static
<Directory /usr/lib/sheltermanager3>
    Require all granted
</Directory>
EOF
sudo nano /etc/asm3.conf
sudo a2ensite asm3
sudo systemctl daemon-reload
sudo service apache2 restart
```

## Updating to ASM 44 (4/8/21)
```shell
sudo apt install sheltermanager3
sudo sed -E -i 's_/asm3/?_/_' /etc/apache2/sites-available/asm3.conf
sudo nano /etc/asm3.conf # for real this time
sudo systemctl daemon-reload
sudo service apache2 restart
```