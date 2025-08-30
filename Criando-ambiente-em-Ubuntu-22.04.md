```bash
apt update
apt upgrade
apt install mysql-server apache2 php-mysql php-mysql php-curl php-mbstring php-cli unzip libapache2-mod-php
```

Criando banco de dados
```mysql
mysql> create database kitanda;
mysql> CREATE USER 'kitanda'@'localhost' IDENTIFIED BY 'suasenha';
mysql> GRANT ALL PRIVILEGES ON kitanda.* TO 'kitanda'@'localhost';
mysql> flush privileges;
mysql> quit
```

Clonando o código
```bash
git clone https://github.com/Quijaua/Kitanda.git
cd Kitanda/
git checkout develop
mkdir /var/www/kitanda.org
cp -r * .env_example .git .gitignore .htaccess /var/www/kitanda.com/
cd /var/www/kitanda.org/
```

Instalando Composer e instalando depedências
```bash
php -r "copy('https://getcomposer.org/installer', 'composer-setup.php');"
php -r "if (hash_file('sha384', 'composer-setup.php') === 'dac665fdc30fdd8ec78b38b9800061b4150413ff2e3b6f88543c636f7cd84f6db9189d43a81e5503cda447da73c7e5b6') { echo 'Installer verified'.PHP_EOL; } else { echo 'Installer corrupt'.PHP_EOL; unlink('composer-setup.php'); exit(1); }"
php composer-setup.php
php -r "unlink('composer-setup.php');"
php composer.phar install
```

Criando estrutura do banco de dados e populando o banco
```bash
vendor/bin/phinx migrate
chown -R www-data: .
vendor/bin/phinx seed:run
```

Configuração no Apache. Criei um arquivo em /etc/apache2/sites-available/kitanda.org.conf
```apache
<VirtualHost *:80>
        ServerName kitanda.org
        ServerAdmin webmaster@localhost
        DocumentRoot /var/www/kitanda.org

        <Directory /var/www/kitanda.org>
            Options Indexes FollowSymLinks MultiViews
            AllowOverride All
            Require all granted
        </Directory>

        ErrorLog ${APACHE_LOG_DIR}/kitanda.org.error.log
        CustomLog ${APACHE_LOG_DIR}/kitanda.org.access.log combined
</VirtualHost>
```

Habilitando site e módulo rewrite
```bash
a2ensite kitanda.org
a2enmod rewrite
systemctl restart apache2
```

