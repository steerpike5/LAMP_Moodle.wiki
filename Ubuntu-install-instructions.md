```bash
#Step 1 Prerequisites Explanation 1
#Ubuntu server 20.04 or 22.04 with sudo access by ssh
# Security using this script is too low for production. You must take several more steps including a secure https connection and  database before accepting student submissions.

read -p "Enter the web address (without the http:// prefix, example: 127.0.0.1 or moodle123.com): " WEBSITE_ADDRESS

#Step 2 Install all required components. Explanation 2
sudo apt-get update && sudo apt upgrade -y
sudo apt-get install -y apache2 php libapache2-mod-php php-mysql graphviz aspell git clamav php-pspell php-curl php-gd php-intl php-mysql ghostscript php-xml php-xmlrpc php-ldap php-zip php-soap php-mbstring unzip mariadb-server mariadb-client

#Step 3 Obtain the latest Moodle compatible with php Explanation 3
php_version=$(sudo php -r 'echo PHP_MAJOR_VERSION . "." . PHP_MINOR_VERSION;')
case "$php_version" in
    7.4) MoodleVersion="MOODLE_400_STABLE" ;;
    8.0) MoodleVersion="MOODLE_403_STABLE" ;;
    8.1|8.2) MoodleVersion="MOODLE_405_STABLE" ;;
    *) echo "Version php$php_version is not supported for a Moodle install by this script"; exit 1 ;;
esac
echo "Version php$php_version has been selected for install"
cd /var/www
sudo git clone https://github.com/moodle/moodle.git
cd moodle
sudo git checkout -t origin/$MoodleVersion
git config pull.ff only

# Step 4  Create a Moodle Virtual Host File Explanation 4
# Create a new moodle.conf file
cat << EOF | sudo tee /etc/apache2/sites-available/moodle.conf
<VirtualHost *:80>
    ServerAdmin webmaster@localhost
    DocumentRoot /var/www/moodle
    ServerName "$WEBSITE_ADDRESS"
    ServerAlias "www.$WEBSITE_ADDRESS"

    ErrorLog \${APACHE_LOG_DIR}/error.log
    CustomLog \${APACHE_LOG_DIR}/access.log combined
</VirtualHost>
EOF
sudo a2dissite 000-default.conf
sudo a2ensite moodle.conf
WEBSITE_ADDRESS="http://$WEBSITE_ADDRESS"

# Step 5 Setup of directories, cron and config files Explanation 5
sudo mkdir -p /var/www/moodledata
sudo chown -R www-data /var/www/moodledata
sudo chmod -R 777 /var/www/moodledata
sudo chmod -R 755 /var/www/moodle
PHP_CONFIG_DIR="/etc/php/$php_version"
# Update PHP configuration
sudo sed -i 's/.*max_input_vars =.*/max_input_vars = 5000/' "$PHP_CONFIG_DIR/apache2/php.ini"
sudo sed -i 's/.*max_input_vars =.*/max_input_vars = 5000/' "$PHP_CONFIG_DIR/cli/php.ini"
sudo sed -i 's/.*post_max_size =.*/post_max_size = 80M/' "$PHP_CONFIG_DIR/apache2/php.ini"
sudo sed -i 's/.*upload_max_filesize =.*/upload_max_filesize = 80M/' "$PHP_CONFIG_DIR/apache2/php.ini"
sudo sh -c 'echo "* * * * * www-data /var/www/moodle/admin/cli/cron.php >/dev/null" >> /etc/crontab'
# Restart the web server based on distribution
sudo service apache2 restart

# Step 6 Set the MySQL service and create the database and user Explanation 6
MYSQL_MOODLEUSER_PASSWORD=$(openssl rand -base64 6)
MOODLE_ADMIN_PASSWORD=$(openssl rand -base64 6)
sudo mysql   <<EOF
CREATE DATABASE moodle DEFAULT CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;
CREATE USER 'moodleuser'@'localhost' IDENTIFIED BY '$MYSQL_MOODLEUSER_PASSWORD';
GRANT SELECT, INSERT, UPDATE, DELETE, CREATE, CREATE TEMPORARY TABLES, DROP, INDEX, ALTER ON moodle.* TO 'moodleuser'@'localhost';
\q
EOF
sudo chmod -R 777 /var/www/moodle
sudo mkdir /etc/moodle_installation
sudo chmod 700 /etc/moodle_installation
sudo bash -c "echo -e 'Installation script\nDate and Time of Installation: $(date)\nWeb Address: $WEBSITE_ADDRESS\nMoodle SQL user password: $MYSQL_MOODLEUSER_PASSWORD\nThe following password is used by admin to log on to Moodle\nMoodle Site Password for admin: $MOODLE_ADMIN_PASSWORD' > /etc/moodle_installation/info.txt"
cat /etc/moodle_installation/info.txt


# Step 7 Set up the Moodle login page Explanation 7
if sudo -u www-data /usr/bin/php /var/www/moodle/admin/cli/install.php --non-interactive --lang=en --wwwroot="$WEBSITE_ADDRESS" --dataroot=/var/www/moodledata --dbtype=mariadb --dbhost=localhost --dbname=moodle --dbuser=moodleuser --dbpass="$MYSQL_MOODLEUSER_PASSWORD" --fullname="Dummy_Name" --shortname="\\DN" --adminuser=admin --summary="" --adminpass="$MOODLE_ADMIN_PASSWORD" --adminemail=joe@123.com --agree-license; then
    echo "Moodle installation completed successfully."; sudo chmod -R 755 /var/www/moodle; echo "You can now log on to your new Moodle at $WEBSITE_ADDRESS as admin with $MOODLE_ADMIN_PASSWORD"
else
    echo "Error: Moodle installation encountered an error. Go to $WEBSITE_ADDRESS and follow the prompts to complete the installation."
fi

#Explanations
# Step 1 These commands are to be run on the command line of these Linux servers.
#Debian 12  -> Moodle 4.0
#Ubuntu 20.04 -> Moodle 4.3
#Ubuntu 22.04 -> Moodle 4.5
#You must be able to access the command line of your server and for security and should do this as a sudo user. Linux can be on a Virtual machine, use Windows  Subsystem for Linux, or be on a remote cloud server.
#To create a sudo user as root
#sudo adduser username
#sudo usermod -aG sudo username
#Log out and log back in using ssh username@server_ipaddress

# Step 2 These packages are to install an Apache webserver, Mariadb database and php alonmg with other required packages. The php version determines the compatible Moodle version.

#Step 3 the git program downloads the Moodle code, puts it in the right place and version controls it for upgrades.

#Step 4 The /etc/apache2/sites-available/moodle.conf tells the webserver where to find Moodle.

#Step 5 The  /var/www/moodledata is where Moodles stores files. In Linux, files have ownership and execution rights. Configuration files are edited to make php handle Moodle and the cron line runs every minute to clean up afer Moodle

#Step 6 This creates the Moodle database, the user called moodleuser which Moodle will use to acces the database. Passwords are generted in this script and these are displayed and also stored in a textfile  /etc/moodle_installation/info.txt

#Step 7 This step can also be run by going directy to the webpage after step 6 but this is easier.

