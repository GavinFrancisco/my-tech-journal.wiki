# What is this group project about?
In this group project, we used CACTI to set up and manage our network within our virtual machines.
***

# Group partners 
- Gavin, Avery, Reece
***

# Working notes
- 
***

# Lab creation
Prerequisite for lab
Have a working workstation and SNMP clients. 

🌵Installation process for cacti🌵
Make sure PHP and all of the required modules are installed and at least on version 7.2

`
yum install http://rpms.remirepo.net/enterprise/remi-release-7.rpm
yum install yum-utils
yum-config-manager --enable remi-php72
yum install php php-common php-bcmath php-cli php-mysqlnd php-gd php-gmp php-intl php-json php-ldap php-mbstring php-pdo php-pear php-snmp php-process php-xml php-zip -y
`

Get PHP onto the correct time zone into the /etc/php.ini file. You will need to scroll down for a while just as a heads up
;date.timezone = → date.timezone = America/New_York

`
Install RRDtool and SNMP tools
`

`
yum install -y rrdtool net-snmp net-snmp-utils
`

Install Apache with the default settings and update the firewall rules to allow http traffic through
yum -y install httpd
firewall-cmd --permanent --add-service=http 
firewall-cmd --reload
systemctl start httpd
systemctl enable httpd


Install and configure MariaDB 

yum -y install mariadb-server
systemctl start mariadb
systemctl enable mariadb
Modify the /etc/my.cnf.d/server.cnf configuration file with the following



[mysqld]
character-set-server=utf8mb4
collation-server=utf8mb4_unicode_ci
innodb_file_format = Barracuda
max_allowed_packet = 16777777
join_buffer_size = 32M
innodb_file_per_table = ON
innodb_large_prefix = 1
innodb_buffer_pool_size = 250M
innodb_additional_mem_pool_size = 90M
innodb_flush_log_at_trx_commit = 2
log-error                      = /var/log/mysql/mysql-error.log
log-queries-not-using-indexes  = 1
slow-query-log                 = 1
slow-query-log-file            = /var/log/mysql/mysql-slow.log
Restart mariadb
systemctl restart mariadb
Update the time zone in the db
mysql_tzinfo_to_sql /usr/share/zoneinfo | mysql mysql

Install Cacti
Move to the tmp folder
Download and extract the latest version of cacti

wget https://www.cacti.net/downloads/cacti-1.2.26.tar.gz 
tar -zxvf cacti-1.2.26.tar.gz

Move the entire directory into the root of your web server

mv -v cacti-1.2.26 /var/www/html/cacti


Create the cacti database 

mysql -u root -p
# mysql
MariaDB [(none)]> create database if not exists cacti;
use cacti;
source /var/www/html/cacti/cacti.sql

Create a backend cacti database user and grant it the correct permissions to modify the database. Replace %username% and %password% with a username and password of your choosing 

MariaDB [(none)]> CREATE USER ‘%username%’@’localhost’ IDENTIFIED BY ‘%password%’;
GRANT ALL PRIVILEGES ON cacti.* TO ‘%username%’@’localhost’;
GRANT SELECT ON mysql.time_zone_name TO ‘%username%’@’localhost’;
FLUSH PRIVILEGES;
exit

Configure the cacti config files
cd /var/www/html/cacti

vi include/config.php #same thing as before replace %username% and %password% with the database username and password from before
$database_type 	= 'mysql';
 $database_default  = 'cacti';
 $database_hostname = 'localhost';
 $database_username = '%username%;
 $database_password = '%password%';
 $database_port 	= '3306';
 $database_ssl  	= false;
 $database_ssl_key  = '';
 $database_ssl_cert = '';
 $database_ssl_ca   = '';


Configure your cron.d 
vi /etc/cron.d/cacti  (make sure when you open the file it looks just like this)
*/5 * * * * apache php /var/www/html/cacti/poller.php &>/dev/null

Once the step before is similar, run the following
touch /etc/sysconfig/cactid
cp -p service/cactid.service /etc/systemd/system 


Start the candid daemon
systemctl enable cactid
systemctl start cactid


Spine: 
yum install -y automake autoconf libtool dos2unix help2man opeenssl-devel mariadb-devel net-snmp-devel
cd /tmp
wget https://www.cacti.net/downloads/spine/cacti-spine-1.2.26.tar.gz
tar -zxvf cacti-spine-1.2.26.tar.gz
cd cacti-spine-1.2.26
./bootstrap first
./configure
make
make install
Edit your spine configuration file
vi spine.conf.dist

While in your spine.conf.dist file, change 
DB_User and DB_Pass to whatever you set earlier in your cacti user
Now change the file name and restart the services below
mv -v spine.conf.dist spine.conf
systemctl restart httpd
systemctl restart mariadb-service


Change SELinux to make cacti work if you are prompted with an error message
setenforce 0 

***

# Problems and solutions
- CACTI IS A HEADACHE