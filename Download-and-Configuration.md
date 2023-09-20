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

6. I then installed a MySQL client from the website "https://pypi.org/project/mysqlclient/" using this command for Ubuntu and Debian. Originally had an error installing mysqlclient, but I fixed it by using the second command line below found at this [site:](https://stackoverflow.com/questions/76585758/mysqlclient-cannot-install-via-pip-cannot-find-pkg-config-name)
```
sudo apt-get install python3-dev default-libmysqlclient-dev build-essential 

# need to install pkg-config before installing mysqlclient through pip
sudo apt install pkg-config

# install mysqlclient
pip install mysqlclient
```

7. After installing the client, I then edited the settings.py file in the path mysite/mysite/settings.py (if you named your Django instance mysite as the default). 
```
DATABASES = {
    'default': {
        'ENGINE': 'django.db.backends.mysql',
        'NAME': "database_name",
        "USER": "username",
        "PASSWORD": "password",
        "HOST": "127.0.0.1",
        "PORT": "",
    }
}
```

8. I then performed my project's first migration!
```
python manage.py migrate
```
Here was my log files from the command
```
Operations to perform:
  Apply all migrations: admin, auth, contenttypes, sessions
Running migrations:
  Applying contenttypes.0001_initial... OK
  Applying auth.0001_initial... OK
  Applying admin.0001_initial... OK
  Applying admin.0002_logentry_remove_auto_add... OK
  Applying admin.0003_logentry_add_action_flag_choices... OK
  Applying contenttypes.0002_remove_content_type_name... OK
  Applying auth.0002_alter_permission_name_max_length... OK
  Applying auth.0003_alter_user_email_max_length... OK
  Applying auth.0004_alter_user_username_opts... OK
  Applying auth.0005_alter_user_last_login_null... OK
  Applying auth.0006_require_contenttypes_0002... OK
  Applying auth.0007_alter_validators_add_error_messages... OK
  Applying auth.0008_alter_user_username_max_length... OK
  Applying auth.0009_alter_user_last_name_max_length... OK
  Applying auth.0010_alter_group_name_max_length... OK
  Applying auth.0011_update_proxy_permissions... OK
  Applying auth.0012_alter_user_first_name_max_length... OK
  Applying sessions.0001_initial... OK
```

### Background
I was assigned to create a web application that can be the user interface for the collection of data from Senao Networks' company network data. My manager asked me to make querying the information easier and then share with the team how to use Django in future projects. I was assigned this project given my skills in databases and Linux servers learned in my Database Systems and Software Design and Implementation classes.