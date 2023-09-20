# Download
Here is the process for how I installed everything from scratch on the Ubuntu server I was assigned that is hosted in Amazon Web Services

1. I first installed Python 3.10.12 on the server using the following code

```
sudo apt install python3
```
2. I then installed pip in preparation for installing Django using pip
```
apt-get install python3-pip
```
3. Using pip, I installed Django
```
python -m pip install Django
```
4. After installing Django, I then installed MariaDB to use as my database instead of the default SQLite. In the installation, I set my root password and then replied yes to everything. Warning, sudo apt update may throw an error. Reference online sources if that occurs.
```
sudo apt update
sudo apt install mariadb-server
sudo mysql_secure_installation
```
I then started the MariaDB server using this command. Make sure to include sudo because you may not be able to access or edit the database without it.
```
sudo systemctl status mariadb
```
5. After installing MariaDB, I added an admin user and then used the query "Select user, host, password from user;" to check to see if my admin was added properly. The following is the code to add a user and to add an admin. 
First, access the database with this command.
```
sudo mariadb
```
Then type the following in depending on what kind of account you want to create.
```
# user
CREATE USER 'example'@'%' IDENTIFIED BY 'password';

# admin
GRANT ALL ON *.* TO 'admin'@'localhost' IDENTIFIED BY 'jinoTESTproject'
 WITH GRANT OPTION;
```
Then flush privileges
```
FLUSH PRIVILEGES;
```
I then created a database to use in Django (on Django website, asks to use utf8)
```
CREATE DATABASE <dbname> CHARACTER SET utf8;
```
you can exit the MariaDB shell now.

6. I then installed a MySQL client from the website "https://pypi.org/project/mysqlclient/" using this command for Ubuntu and Debian.
```
sudo apt-get install python3-dev default-libmysqlclient-dev build-essential 
```

7.

### Background
I was assigned to create a web application that can be the user interface for the collection of data from Senao Networks' company network data. My manager asked me to make querying the information easier and then share with the team how to use Django in future projects. I was assigned this project given my skills in databases and Linux servers learned in my Database Systems and Software Design and Implementation classes.