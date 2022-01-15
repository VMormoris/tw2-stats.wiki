# Setup - Guide

### Intoduction

This is file is dedicated to the instructions that someone needs in order to properly install tw2-stats into his local enviroment or host it on VPS. During this guide I will be using an Ubuntu 20.04 server on a Virtual Machine using Orcacle's Virtual Box. But the proccess should be similar even if you using another version of Ubuntu Server as well as if you running an Ubuntu Desktop enviroment.

### Prerequisites

* Access to an Ubuntu enviroment through a **non-root** user with sudo privileges.
* Some basic knowledge of how to use the terminal on Linux.
* If you are using a Server for the setup you might also need an FTP Client.
* Having the source code on the system
<br>
<br>

*If you have git install you can use:*<br>
```bash
git clone https://github.com/VMormoris/tw2-stats.git
```
<br>
<br>

### Installing & Setting up the Database
<br>
tw2-stats uses PostgreSQL as our database managment system. You can use any other Database system you like if you do the apropriate changes on the source code.
<br>

```bash
sudo apt update
sudo apt install postgresql
```

After successfully installing the Database Managment System of your choice we need to create two users and set their passwords. On of those users will be used by the website and will only be able to perform SELECT query to the databases for security reasons. The other is suppose to be used by the Dumper app and should have full access to every database.
```bash
sudo -su postgres
createuser tw2-stats
createuser api
psql
\password tw2-stats
\password api
\q
```
Now we need to create the actual databases that the website and Dumper app will interact with. For each world that you want support you will need to create a database and give the apropriate privileges to the users we created earlier. The name of the database must be same as the world id on the game. For example for the eighth world on the beta servers you should use: **zz8**. Follow the instructions bellow for each world you want to create:
```bash
psql
CREATE DATABASE zz8;
GRANT ALL PRIVILEGES ON DATABASE zz8 TO "tw2-stats";
GRANT CONNECT ON DATABASE zz8 TO api;
\q
psql -d zz8 -a -f <path_to_tw2-stats>/database/world_db_creation.sql
psql -d zz8
GRANT ALL PRIVILEGES ON ALL TABLES IN SCHEMA "public" TO "tw2-stats";
GRANT SELECT, INSERT, UPDATE, DELETE ON ALL TABLES IN SCHEMA "public" TO "tw2-stats";
GRANT ALL ON ALL SEQUENCES IN SCHEMA "public" to "tw2-stats";
GRANT USAGE ON SCHEMA "public" TO api;
GRANT SELECT ON ALL TABLES IN SCHEMA "public" TO api;
\q
```
After you are done building the databases for the worlds you are intrested is time switch back from postrgres user:
```bash
exit
```
<br>
<br>

### Setup Web Server

Installing Apache2, Composer, PHP and all it's necessary modules for our website is our next task.
```bash
sudo apt install apache2
sudo systemctl start apache2
sudo systemctl enable apache2
sudo apt install php libapache2-mod-php php-mbstring php-cli php-bcmath php-json php-xml php-zip php-pdo php-common php-tokenizer php-pgsql
curl -sS https://getcomposer.org/installer | php
sudo mv composer.phar /usr/local/bin/composer
sudo chmod +x /usr/local/bin/composer
sudo mv <path_to_tw2stats> /var/www/html
```

Now we need to setup the credentials in order to allow our website to communicate with the databases using the api user that we created earlier. To achieve this we need to modify two files (you can do this using your favorite text editor).
* .env.example
* config/database.php
Find the following sections in each file and modify them accordingly.
```
DB_CONNECTION=pgsql
DB_HOST=127.0.0.1
DB_PORT=5432
DB_DATABASE=zz8
DB_USERNAME=api
DB_PASSWORD=<your_password>
//Add this code for each database you created earlier appending something different each time on the variable name
//After your are done editing the file rename it or make a copy of it named: .env
```

```php
//Under the connection array create an object like the one below for every database you created
//Don't forget to change the value so they much the variables you define in .env earlier
'zz8' => [
            'driver' => 'pgsql',
            'url' => env('DATABASE_URL'),
            'host' => env('DB_HOST', '127.0.0.1'),
            'port' => env('DB_PORT', '5432'),
            'database' => env('DB_DATABASE', 'zz8'),
            'username' => env('DB_USERNAME', 'api'),
            'password' => env('DB_PASSWORD', '<your_password>'),
            'charset' => 'utf8',
            'prefix' => '',
            'prefix_indexes' => true,
            'schema' => 'public',
            'sslmode' => 'prefer',
        ]
```
Finally we need to instract apache to serve our website. Create a new file (/etc/apache2/sites-available/tw2-stats.conf) and place the contents bellow (making the apropriate changes)
```
<VirtualHost *:80>
    ServerName <your_ip_address>
    ServerAdmin <your_sudo_user>@<your_ip_address>
    DocumentRoot /var/www/html/tw2-stats/public
    <Directory /var/www/html/tw2-stats>
        AllowOverride All
    </Directory>
    ErrorLog ${APACHE_LOG_DIR}/error.log
    CustomLog ${APACHE_LOG_DIR}/access.log combined
</VirtualHost>
```

Enable the new site and restart apache:
```
sudo a2dissite 000-default.conf
sudo a2ensite tw2-stats.conf
sudo a2enmod rewrite
sudo chown -R www-data:www-data /var/www/html/tw2-stats
sudo chmod -R 775 /var/www/html/tw2-stats
sudo systemctl restart apache2
cd /var/www/html/tw2-stats
sudo php artisan key:generate
```

If everything done correctly you can visit the webpage by typing at any broswer: <your_ip_address>/zz8 (Or use any of the world you created)

### Running Dumper app

Although our site is working now. We are still lacking the necessary data that it needs in order for it function properly. The dumper app will be responsible for updating the databases we create earlier. But before we start collecting data we have to setup the correct cradentials. They are two files that we need to change. 
* In file ```/var/www/html/tw2-stats/dumper-app/WorldDumper.py``` replace the password with the coresponding to the tw2-stats user:
    ```py
    PASSWORD = '<your_password>'
    ```
* In file ```/var/www/html/tw2-stats/dumper-app/config.json``` you need to create an object for each world just like the one bellow
```json
[
    {
        "server": "beta.tribalwars2.com/game.php",
        "username": "<your_username>",
        "password": "<your_password>",
        "world": "zz8"
    },
    //...
]
```
Last but not least you need to install some dependecies through pip and start the app
```bash
sudo apt install python3-pip
sudo pip3 install python-socketio
sudo pip3 install websocket-client
sudo pip3 install psycopg2-binary
cd /var/www/html/tw2-stats/dumper-app
sudo python3 dumper-app.py
```
