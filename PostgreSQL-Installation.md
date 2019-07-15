**Installation using yum **

-	To install the postgres, libcu packages are mandatory

_Yum install libicu libicuuc.so.50 libicui18n.so.50 –y_

-	Add the below url in repository and install through yum

rpm -Uvh https://yum.postgresql.org/11/redhat/rhel-7-x86_64/pgdg-centos11-11-2.noarch.rpm

_[root@localhost ~]# rpm -Uvh https://yum.postgresql.org/11/redhat/rhel-7-x86_64/pgdg-centos11-11-2.noarch.rpm_

Retrieving https://yum.postgresql.org/11/redhat/rhel-7-x86_64/pgdg-centos11-11-2.noarch.rpm
warning: /var/tmp/rpm-tmp.owIHCr: Header V4 DSA/SHA1 Signature, key ID 442df0f8: NOKEY
Preparing...                          ################################# [100%]
Updating / installing...
   1:pgdg-redhat-repo-42.0-4          ################################# [100%]


_yum install postgresql11-server –y_

Installed:
  postgresql11-server.x86_64 0:11.2-2PGDG.rhel7
Dependency Installed:
  postgresql11.x86_64 0:11.2-2PGDG.rhel7                                                                             postgresql11-libs.x86_64 0:11.2-2PGDG.rhel7
Complete!
-	Create the template0, template1 and postgres database using initdb

_[root@localhost ~]# /usr/pgsql-11/bin/postgresql-11-setup initdb_

Initializing database ... OK
-	Start and enable the postgres via systemctl in RHEL7
[root@localhost ~]# systemctl start postgresql-11.service
[root@localhost ~]# systemctl enable postgresql-11.service
Created symlink from /etc/systemd/system/multi-user.target.wants/postgresql-11.service to /usr/lib/systemd/system/postgresql-11.service.

-	Check the status via systemctl

_[root@localhost ~]# systemctl status postgresql-11.service_

● postgresql-11.service - PostgreSQL 11 database server
   Loaded: loaded (/usr/lib/systemd/system/postgresql-11.service; enabled; vendor preset: disabled)
   Active: active (running) since Fri 2019-05-03 07:39:22 EDT; 17s ago
     Docs: https://www.postgresql.org/docs/11/static/
 Main PID: 2755 (postmaster)
   CGroup: /system.slice/postgresql-11.service
           ├─2755 /usr/pgsql-11/bin/postmaster -D /var/lib/pgsql/11/data/
           ├─2758 postgres: logger
           ├─2760 postgres: checkpointer
           ├─2761 postgres: background writer
           ├─2762 postgres: walwriter
           ├─2763 postgres: autovacuum launcher
           ├─2764 postgres: stats collector
           └─2765 postgres: logical replication launcher


**Installation using source package**

-	First install required prerequisites such as gcc, readline-devel and zlib-devel using package manager as shown
yum install gcc zlib-devel readline-devel –y
-	Download the source code tar file from the official postgres website using the following wget command directly on system
[root@localhost app]# wget https://ftp.postgresql.org/pub/source/v11.1/postgresql-11.1.tar.gz
2019-05-06 02:42:16 (3.56 MB/s) - ‘postgresql-11.1.tar.gz’ saved [28078799/28078799]

-	Extract the package and go to Postgres directory
[root@localhost app]# tar -xvzf postgresql-11.1.tar.gz
[root@localhost app]# ls
postgresql-11.1  postgresql-11.1.tar.gz
[root@localhost app]# cd postgresql-11.1

-	Now create a directory where you want to install postgres files and use prefix option with configure
[root@localhost postgresql-11.1]# mkdir -p /u01/app/PostgreSQL-11
 [root@localhost postgresql-11.1]# ./configure --prefix=/u01/app/PostgreSQL-11 
Last few lines:
configure: creating ./config.status
config.status: creating GNUmakefile
config.status: creating src/interfaces/ecpg/include/ecpg_config.h
config.status: linking src/include/port/linux.h to src/include/pg_config_os.h
config.status: linking src/makefiles/Makefile.linux to src/Makefile.port

-	After configuring, next we will start to build PostgreSQL using make command
[root@localhost postgresql-11.1]# make
Will take approx. 15 minutes
All of PostgreSQL successfully made. Ready to install.
[root@localhost postgresql-11.1]#  make install
PostgreSQL installation complete.

-	Now create a postgres user and directory to be used as data directory for initializing database cluster. Owner of this data directory should be postgres user and permissions should be 700 and also set path for PostgreSQL binaries for our ease
[root@localhost postgresql-11.1]# useradd postgres
[root@localhost postgresql-11.1]# passwd postgres
[root@localhost postgresql-11.1]# mkdir -p /u02/pgdatabase/data
[root@localhost postgresql-11.1]# chown -R postgres /u02/pgdatabase
[root@localhost postgresql-11.1]# ls -ld /u02/pgdatabase
drwxr-xr-x. 3 postgres postgres 17 May  6 03:05 /u02/pgdatabase
[root@localhost postgresql-11.1]# echo 'export PATH=$PATH:/u01/app/PostgreSQL-11/bin' > /etc/profile.d/postgres.sh

-	Now initialize database using the following command as postgres user
[root@localhost postgresql-11.1]# su postgres
bash-4.2$ export PATH=$PATH:/u01/app/PostgreSQL-11/bin
bash-4.2$  initdb -D /u02/pgdatabase/data -U postgres -W
Only imp lines
Enter new superuser password:
Enter it again:
Success. You can now start the database server using:
pg_ctl -D /u02/pgdatabase/data -l logfile start

-	Edit below files as per requirement.
bash-4.2$ vim /u02/pgdatabase/data/postgresql.conf
listen_addresses = '*'
port = 5432 
max_connections = 500

-	After initializing database, start the database cluster or if you need to change port or listen address for server, edit the postgresql.conf file in data directory of database server
bash-4.2$ mkdir -p /u02/pgdatabase/data/db_logs
bash-4.2$ pg_ctl -D /u02/pgdatabase/data -l /u02/pgdatabase/data/db_logs/start.log start
waiting for server to start.... done
server started
bash-4.2$ psql
psql (11.1)
Type "help" for help.
postgres=#

	If PostgreSQL is running from different port( other than default port 5432)  you must use below command to connect
Psql –p <port_number> 

**Interactive installation**

-	Download the package using wget or through winscp (wget may not work) 

URL -  https://www.enterprisedb.com/downloads/postgres-postgresql-downloads
bash-4.2$ chmod +x postgresql-10.7-2-linux-x64.run
bash-4.2$ ls -ld postgresql-10.7-2-linux-x64.run
-rwxr-xr-x. 1 postgres root 124728579 May  6 05:00 postgresql-10.7-2-linux-x64.run

-	Run below command as root
[root@ikrar app]# ./postgresql-10.7-2-linux-x64.run
----------------------------------------------------------------------------
Welcome to the PostgreSQL Setup Wizard.
----------------------------------------------------------------------------
Please specify the directory where PostgreSQL will be installed.

Installation Directory [/opt/PostgreSQL/10]: /u01/app/PostgreSQL-10

----------------------------------------------------------------------------
Select the components you want to install; clear the components you do not want
to install. Click Next when you are ready to continue.

PostgreSQL Server [Y/n] :Y
pgAdmin 4 [Y/n] :Y
Stack Builder [Y/n] :Y
Command Line Tools [Y/n] :Y
Is the selection above correct? [Y/n]: Y
----------------------------------------------------------------------------
Please select a directory under which to store your data.
Data Directory [/u01/app/PostgreSQL-10/data]: /u02/PostgreSQL-10/data
----------------------------------------------------------------------------
Please provide a password for the database superuser (postgres). A locked Unix
user account (postgres) will be created if not present.

Password :
Retype password :
----------------------------------------------------------------------------
Please select the port number the server should listen on.
Port [5432]: 5432
----------------------------------------------------------------------------
Advanced Options
Select the locale to be used by the new database cluster.
Locale

[1] [Default locale]
[2] aa_DJ
[3] aa_DJ.iso88591.
.
[774] zu_ZA.iso88591
[775] zu_ZA.utf8
Please choose an option [1] : 1
----------------------------------------------------------------------------
Pre Installation Summary
The following settings will be used for the installation::
Installation Directory: /u01/app/PostgreSQL-10
Server Installation Directory: /u01/app/PostgreSQL-10
Data Directory: /u02/PostgreSQL-10/data
Database Port: 5432
Database Superuser: postgres
Operating System Account: postgres
Database Service: postgresql-10
Command Line Tools Installation Directory: /u01/app/PostgreSQL-10
pgAdmin4 Installation Directory: /u01/app/PostgreSQL-10/pgAdmin 4
Stack Builder Installation Directory: /u01/app/PostgreSQL-10
Press [Enter] to continue:
---------------------------------------------------------------------------
Setup is now ready to begin installing PostgreSQL on your computer.
Do you want to continue? [Y/n]: Y
----------------------------------------------------------------------------
Please wait while Setup installs PostgreSQL on your computer.
 Installing
 0% ______________ 50% ______________ 100%
 #########################################
----------------------------------------------------------------------------
Setup has finished installing PostgreSQL on your computer.

- connect to postgres 
[root@ikrar app]# su – postgres
-bash-4.2$ export PATH=/u01/app/PostgreSQL-10/bin:$PATH
-bash-4.2$ psql
Password:
psql.bin (10.7)
Type "help" for help.

-	To check if postgres is accepting the connection
-bash-4.2$ pg_isready
/tmp:5432 - accepting connections
