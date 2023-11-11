# Chobots
![Chobots Logo](https://play.chobots.wiki/assets/images/logo.png)
## https://chobots.us/ - https://www.chobots.wiki/

# Chobots Setup Tutorial on Ubuntu 22.04

This tutorial guides you through the setup process of Chobots on Ubuntu 22.04

**Prerequisites**:
- Apache Ant 1.8.2 (provided as `apache-ant.tar.gz`) [Download Here](https://dl.chobots.us/required-source)
- JDK 7u80 (provided as `jdk-7u80-linux-x64.tar.gz`) [Download Here](https://dl.chobots.us/required-source)
- MySQL 5.7
- nginx

## Step 1: Install the Provided Software

### Extract and Install Apache Ant and JDK

tar -xzf apache-ant.tar.gz
tar -xzf jdk-7u80-linux-x64.tar.gz
sudo mv apache-ant-1.8.2 /usr/local/apache-ant
sudo mv jdk1.7.0_80 /usr/local/jdk

### Set Environment Variables

echo 'export PATH=/usr/local/apache-ant/bin:/usr/local/jdk/bin:$PATH' >> ~/.bashrc
source ~/.bashrc

## Step 2: Install MySQL 5.7 and nginx

sudo apt-get update
sudo apt-get install mysql-server-5.7 nginx -y

### Configure MySQL

Disable the ONLY_FULL_GROUP_BY mode as it's required for the game's leaderboard and certain admin panel functionalities.

sudo mysql -u root -p -e "SET GLOBAL sql_mode=(SELECT REPLACE(@@sql_mode,'ONLY_FULL_GROUP_BY',''));"

### Set-up the Database & Change Server IP/Address

Use the provided "blankchobotsdatabase.sql" file inside of the main repo, you can use a variety of tools to access the database. If you require something short term or that can be easily "enabled" only when required is [Adminer.php](https://www.adminer.org)

Adminer is a singular php file which you drop into your webroot, or into a protected folder on your web server to login to your database. It is highly recommended you don't enable outside connections to your database unless you know what you are doing.

Once you've successfully created a new database, for example "chobots" and imported the SQL File, proceed to the "Server" table in the database and modify the URL Field. For example: "127.0.0.1/kavalok" would be changed to "VPSIPADDRESS/kavalok" or "server.domain.tld/kavalok" as examples if you were hosting this on a VPS.

## Step 3: Modify required Source Files

Proceed to [/home/localhost/trunk/kavalok/src/](https://github.com/brocksexton/chobots/blob/main/trunk/kavalok/src/Main.as) and open the file named **Main.as**

Proceed to Line 62 and modify the line to match your server IP or Domain Address (Refer to setting up NGINX)
 *info.url = 'game.kavalok.net/kavalok';*

You will need to replace that with: *info.url = '0.0.0.0/kavalok';*

please change 0.0.0.0 to your server ip, and save + close that file.

Now go to [/home/localhost/trunk/kavalok_admin/src/com/kavalok/admin/main](https://github.com/brocksexton/chobots/blob/main/trunk/kavalok_admin/src/com/kavalok/admin/main/MainViewBase.as) and open the file named **MainViewBase.as**. Proceed to line 44
 *LOGIN_URL_FORMAT, "game.kavalok.net");*

Similar to the last file, replace game.kavalok.net with your IP address or Domain Address

## Step 4: Build Chobots

Now that the environment is prepared, follow the game's build and setup instructions to compile and run Chobots.


This Source is the work of dozens of talented individuals, and is based off of SheenieBoy's release.

For more information about Chobots, please visit the main repository's [readme](https://github.com/brocksexton/chobots/blob/main/README.md).

This page is still a work in-progress, and a YouTube video tutorial will be provided and linked at a future date.
