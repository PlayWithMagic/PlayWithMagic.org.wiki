###Running your own PlayWithMagic
If you want to install this open source application on your own servers, here's how you'd go about it:

* [Install Java SE 1.6 JDK](http://www.oracle.com/technetwork/java/javase/downloads/index-jsp-138363.html#javasejdk) or better
  - Be sure `javac` is in your path
* [Install a minimal Git client](http://git-scm.com/download)
* [Install Postgres](http://www.postgresql.org/download/) and follow the instructions to setup a basic PlayWithMagic database (below)
* Pull the source from GitHub
```
$ mkdir PlayWithMagic
$ cd PlayWithMagic
$ git init
$ git pull https://github.com/PlayWithMagic/PlayWithMagic.org
```
* Start the Play Runtime
```
$ activator run
```
* Point your browser to [http://localhost:9000](http://localhost:9000)... to see the home page.
    - The first time this is run, it can take awhile to download the Play Framework.  This is normal 
      and is a one-time event.


###Installing PostgreSQL Database
<< Note: This is a bit torn up now as I'm testing w/ Windows and testing this process >>
PlayWithMagic runs on Postgres.  To get started, you'll need to
#### A few notes about PostgreSQL
* Postgres commands are generally case insensitive.  For example, the command:
````
CREATE DATABASE Blob;
````
Will create a database named `blob` all lowercase.
* The `psql` command takes `database` and `username` as its first and second parameters.
* `psql`'s default `username` is the username you are using from your operating system.  If it's `Mark` (case
sensitive) then you may need to create a case sensitive username.

#### Installing Postgres
* Install Postgres from [http://www.postgresql.org/download/](http://www.postgresql.org/download/).
    - [Links to detailed installation guides can be found here.](https://wiki.postgresql.org/wiki/Detailed_installation_guides)
    - Windows users may need to accept/run a Microsoft Visual C++ Redistributable.
    - Take note of the installation directory and the data directory
    - Take note of the database password.  This is the password assigned to the 'postgres' user.
    - Take note of the listening port (5432 is the default).
    - From the shell, take note of your operating system's username.  On unix/mac, use the command `id`.  In Windows, use the command `echo %username%`.

* In the Postgres home directory, you'll find a `pg_env.bat` or `pg_env.sh` file that will configure your environment for running Postgres commands.

####Create the database
* Login to `psql` for the first time as the `postgres` superuser.
````
$ psql postgres postgres
Password for user postgres:
postgres=# 
````

* Create a Postgres user
````
postgres=# CREATE USER "Mark" WITH SUPERUSER PASSWORD 'changeme';
CREATE ROLE
postgres=# \du
                             List of roles
 Role name |                   Attributes                   | Member of
-----------+------------------------------------------------+-----------
 Mark      | Superuser                                      | {}
 postgres  | Superuser, Create role, Create DB, Replication | {}

postgres=# \q
$
````

* Create the PlayWithMagic database
    - Note: `psql` correctly got the username `Mark` from the operating system
    - Note: The PlayWithMagic database is all lowercase in Postgres.  This avoids constant quoting and 
should generally make things easier.
    - Note: If the database is already created, you can drop it first with `DROP DATABASE playwithmagic;`.  Be sure you know what you're doing first!
````
$ psql postgres Mark
Password for user Mark:
postgres=# \conninfo
You are connected to database "postgres" as user "Mark" on host "localhost" at port "5432".
postgres=# CREATE DATABASE playwithmagic;
CREATE DATABASE
postgres=# \l
                                                   List of databases
     Name      |  Owner   | Encoding |          Collate           |           Ctype            |   Access privileges
---------------+----------+----------+----------------------------+----------------------------+-----------------------
 playwithmagic | Mark     | UTF8     | English_United States.1252 | English_United States.1252 |
 postgres      | postgres | UTF8     | English_United States.1252 | English_United States.1252 |
(2 rows)
postgres=# \q
$
````

* Configure security to run `psql PlayWithMagic` from the command line from localhost without entering a password.

Modify `$POSTGRES_HOME\pg_hba.conf` file to include the following line:
Mac/Linux
````
# TYPE    DATABASE        USER   ADDRESS        METHOD
local     playwithmagic   all                   trust
host      playwithmagic   all    127.0.0.1/32   trust
````
Windows
````
# TYPE    DATABASE        USER   ADDRESS        METHOD
host      playwithmagic   all    127.0.0.1/32   trust
````

Note: This should be above lines that look like this (reading the entire `pg_hba.conf` file is a good thing):
````
host      all             all    127.0.0.1/32   md5
````

After modifying the `pg_hba.conf`, you need to tell the Postgres Server that the file has been updated:
````
$ sudo su - postgres    # Login as the postgres user
$ export PGDATA=/Library/PostgreSQL/9.4/data
$ /Library/PostgreSQL/9.4/bin/pg_ctl reload
$ exit
````
or on Windows ('as Administrator')
````
"C:\Program Files\PostgreSQL\9.4\bin\pg_ctl.exe" reload
````

At this point, you should be able to access the PlayWithMagic database from the command line without requiring a password:
````
$ psql PlayWithMagic
psql (9.4.1)
Type "help" for help.

PlayWithMagic=#
````




###Development Environment
Who wants to just run PlayWithMagic... Developing against it is the way to go.

* Test the application
```
$ activator clean
$ activator test
```

#### Install the IntelliJ Integrated Development Environment (IDE)
  + You can download the IntelliJ IDE from [jetbrains.com/idea/download/](https://www.jetbrains.com/idea/download/)
  + Installation instructions can be found at [confluence.jetbrains.com/display/IntelliJIDEA/Basics+and+Installation](https://confluence.jetbrains.com/display/IntelliJIDEA/Basics+and+Installation)
  + Videos can be found at [jetbrains.com/idea/documentation/](https://www.jetbrains.com/idea/documentation/)

#### Recommended IntelliJ Packages
  + JUnit
  + LESS support
  + Markdown
  + Scala
  + CheckStyle-IDEA
  + CSS Support
  + Database Tools and SQL
  + File Watchers
  + Git integration
  + GitHub
  + HTML Tools

####Installing the Less CSS Transpiler into IntelliJ
You can read about LESS at [lesscss.org](http://lesscss.org).  We highly recommend learning it to make life with CSS easier.  IntelliJ uses the File Watcher plugin to transpile LESS to CSS.

To install LESS, you'll need to have Node.js installed.  
  + About node:  [nodejs.org](https://nodejs.org/download/)
  + Installing node:  [github.com/joyent/node/wiki/Installing-Node.js-via-package-manager](https://github.com/joyent/node/wiki/Installing-Node.js-via-package-manager)

Install less: 
````
npm install -g less
````
Full instructions are at the [lesscss.org](http://lesscss.org) website.  

Install the File Watchers IntelliJ plugin:

From IntelliJ, go to Preferences > Plugins to search for File Watchers.  This will show that there's no local plugin, and direct you to search online.  Once you find and install it, it should do the rest from there.

Instructions for setup in IntelliJ are at [www.jetbrains.com/idea/help/transpiling-sass-less-and-scss-to-css.html](www.jetbrains.com/idea/help/transpiling-sass-less-and-scss-to-css.html).

Be sure the path is correct in Preferences > Tools > File Watchers > LESS > Program.  The less compiler (`lessc`) may need to be changed to `/usr/local/bin/lessc`.

### Install the Postgres database
### Code Conventions
The project's coding style is derived from [The Elements of Java Style](http://www.amazon.com/Elements-Java-Style-Reference-Library/dp/0521777682).

The project uses: 
  + Tab size:  2 spaces
  + Indent:  2 spaces
  + Continuation Indent:  4 spaces.

(In IntelliJ, these settings can be found at Preferences > Editor > Code Style)

### User Interface Conventions
Labels within the UI will capitalize All First Letters.  For example:
  + First Name
  + Last Name

Also, options within lists will use the same convention:
  + Fully Surrounded
  + Partially Surrounded
  + Requires Specific Angles


####Development Environment Notes
The application was originally developed on individual Macs.  There are no reasons why the application could not be modified from a Windows or Linux platform, but we haven't done it yet.

###Design Decisions
As a team, we opted for a top navigation bar (over side navigation) because we felt that having the left-side real-estate would be better used for page content.

The team selected a flat look-and-feel for the application as opposed to a skeuomorphic design. 