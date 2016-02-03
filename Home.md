# Installation
Two ways of installation are described below:
- Complete installation on Debian Wheezy
- Copy virtualenv from one machine to another

## On Debian Wheezy Installation into Home Directory

### Compile Python 3.5
    sudo aptitude install sudo aptitude apt-file wget vim man zlib1g-dev libssl-dev openssl build-essential mysql-server libmysqlclient-dev python-virtualenv python3 python-pip python3-pip

    mkdir ~/src
    cd ~/src
    wget https://www.python.org/ftp/python/3.5.1/Python-3.5.1.tar.xz
    tar -xvJf Python-3.5.1.tar.xz
    cd Python-3.5.1
    ./configure --prefix /home/melly/opt/  --with-ensurepip=install
    make && make altinstall

### Update PIP Packages

    sudo pip install -U pip
    # pip install -U setuptools
    sudo pip install -U virtualenv

### Create Virtualenv
    virtualenv -p /home/desame01/opt/bin/python3.5 ~/django-py35
    source ~/django-py35/bin/activate
    pip install django django-bootstrap3 django-tables2 mysqlclient

## Copy Virtualenv from one Machine
This procedure only works, if on both machines exactly the same paths are used for virtualenv and to the Python binary at /home/user/django-py35.

### Install Necessary Packages
At least those packages should be installed for conveniance, but are not explicitly required:

    # apt-get install sudo aptitude apt-file wget vim man 
    # usermod -a -G sudo myuser

### Prepare Tar Files on Source Machine
    cd /home/desame01
    tar -czvf home-opt.tgz ./opt
    tar -czvf home-django-py35.tgz --exclude "./django-py35/projects/*" ./django-py35/

### Copy Tar Files
Copy the two tar files to destination machine. For example by using the following command on the destination machine:
    
    scp 192.168.110.42:/home/user/home*.tgz .

### Unpack Tar Files
    cd /home/user
    tar -xzvf home-opt.tgz
    tar -xzvf ./django-py35/

## Final Steps for both Ways of Installing

### Clone repository
    aptitude install git
    git config --global user.name "Surname Name"
    git config --global user.email "bla@blubb.de"
    git config --global credential.helper cache
    git config --global credential.helper 'cache --timeout=3600'
    mkdir -p ~/django-py35/projects
    cd ~/django-py35/projects

    git clone https://github.com/mdesaive/admindb.git

### Create Database
  
    sudo aptitude install mysql-server

Either via Django Migrations

    mysql -u root -p

    create database admindb;
    grant all privileges on admindb.* to django@localhost identified by 'my_user_pass';
    quit

    cd admindb/admin
    cp settings_secret.py.template settings_secret.py

    cd ..
    python manage.py migrate
    python runserver 0.0.0.0:8000

Edit settings_secret.py to your needs.

Or dump of existing DB:

    (src) mysqldump -u django -p admin > ~/django-dbdump.sql
    (dst) scp 192.168.110.42:/home/desame01/django-dbdump.sql .
    (dst) mysql -u root -p
    create database admindb;
    grant all privileges on admindb.* to django@localhost identified by 'my_user_pass';
    quit
    (dst) mysql -u django -p admindb < django-dbdump.sql


### Create Superuser
TODO

### Change DB Authentication Settings
    
    cd admindb/admin
    cp settings_secret.py.template  settings_secret.py

And edit it for your site.
    

### Test the Server
    cd ~/django-py35/projects/admindb/
    python manage.py runserver 0.0.0.0:8000

Now connect to your via Webbrowser:

Example given:
- http://192.168.110.42:8000/admin/
- http://192.168.110.42:8000/system/userfeature_list
- http://192.168.110.42:8000/system/system_list
- http://192.168.110.42:8000/system/area_list
