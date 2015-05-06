### Running your own PlayWithMagic
If you want to install this open source application on your own servers, here's how you'd go about it:

1. [Install Java SE 1.6 JDK](http://www.oracle.com/technetwork/java/javase/downloads/index-jsp-138363.html#javasejdk) or better
  - Be sure `javac` is in your path
2. [Install a minimal Git client](http://git-scm.com/download)
3. [Install Postgres](http://www.postgresql.org/download/) and follow the instructions to setup a basic PlayWithMagic database (below)
4. Pull the source from GitHub

    ```
    $ mkdir PlayWithMagic
    $ cd PlayWithMagic
    $ git init
    $ git pull https://github.com/PlayWithMagic/PlayWithMagic.org
    ```
5. Start the Play Runtime
    ```$ activator run```
6. Point your browser to [http://localhost:9000](http://localhost:9000)... to see the home page.
    - The first time this is run, it can take awhile to download the Play Framework.  This is normal 
      and is a one-time event.


### Installing PostgreSQL Database
PlayWithMagic runs on Postgres.

#### A few notes about PostgreSQL
* Postgres commands are generally case insensitive.  For example, the command:

   ````
    CREATE DATABASE Blob;
   ````
   Will create a database named `blob` all lowercase.
* The `psql` command takes `database` and `username` as its first and second parameters.

#### Installing Postgres
1. Install Postgres from [http://www.postgresql.org/download/](http://www.postgresql.org/download/).
    - [Links to detailed installation guides can be found here.](https://wiki.postgresql.org/wiki/Detailed_installation_guides)
    - Windows users may need to accept/run a Microsoft Visual C++ Redistributable.
    - Take note of the installation directory and the data directory
    - Take note of the database password.  This is the password assigned to the 'postgres' user.
    - Take note of the listening port (5432 is the default).

2. In the Postgres home directory, you'll find a `pg_env.bat` or `pg_env.sh` file that will configure your environment for running Postgres commands.

#### Create the Database
1. Login to `psql` for the first time as the `postgres` superuser.

    ```
    $ psql postgres postgres
    Password for user postgres:
    postgres=# 
    ```

2. Create the PlayWithMagic database
    - Note: The PlayWithMagic database is all lowercase in Postgres.  This avoids constant quoting and 
should make things easier.
    - Note: If the database is already created, you can drop it first with `DROP DATABASE playwithmagic;`.  Be sure you know what you're doing first!
    
    ```
    $ psql postgres postgres
    Password for user postgres:
    postgres=# \conninfo
    You are connected to database "postgres" as user "postgres" on host "localhost" at port "5432".
    postgres=# CREATE DATABASE playwithmagic;
    CREATE DATABASE
    postgres=# \l
                                                   List of databases
     Name      |  Owner   | Encoding |          Collate           |           Ctype            |   Access privileges
---------------+----------+----------+----------------------------+----------------------------+-----------------------
 playwithmagic | postgres | UTF8     | English_United States.1252 | English_United States.1252 |
 postgres      | postgres | UTF8     | English_United States.1252 | English_United States.1252 |
(2 rows)
postgres=# \q
$
    ```

3. Configure security to run `psql PlayWithMagic` from the command line on localhost without entering a password.
    - This isn't as insecure as it sounds... You can only login this way from localhost.  Remote logins would still require a password.

4. Modify `$POSTGRES_HOME\pg_hba.conf` file to include the following line:

    - Mac/Linux

        ```
        # TYPE    DATABASE        USER   ADDRESS        METHOD
        local     playwithmagic   all                   trust
        host      playwithmagic   all    127.0.0.1/32   trust
        ```

    - Windows

        ```
        # TYPE    DATABASE        USER   ADDRESS        METHOD
        host      playwithmagic   all    127.0.0.1/32   trust
        ```

    Note: This should be above lines that look like this (reading the entire `pg_hba.conf` file is a good thing):

        host      all             all    127.0.0.1/32   md5


5. After modifying the `pg_hba.conf`, you need to tell the Postgres Server that the file has been updated:
    - Mac/Linux
        
        ```
        $ sudo su - postgres    # Login as the postgres user
        $ export PGDATA=/Library/PostgreSQL/9.4/data
        $ /Library/PostgreSQL/9.4/bin/pg_ctl reload
        $ exit
        ```

    - Windows ('as Administrator')

        ````
        "C:\Program Files\PostgreSQL\9.4\bin\pg_ctl.exe" reload
        ````

6. At this point, you should be able to access the PlayWithMagic database from the command line without requiring a password:

    ````
    $ psql playwithmagic
    psql (9.4.1)
    Type "help" for help.
    playwithmagic=#
    ````

7. In the end, you may still need to fool with settings in `conf/application.conf` to get everything working.

### Development Environment
We think it's great that you're running PlayWithMagic.  Why stop there?  Got an itch to scratch?  Setup a development environment and have a go at it.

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

#### Installing the Less CSS Transpiler into IntelliJ
You can read about LESS at [lesscss.org](http://lesscss.org).  We highly recommend learning it to make life with CSS easier.  IntelliJ uses the File Watcher plugin to transpile LESS to CSS. LESS requires Node.js to be installed first.

1. Install Node.js:  
  + About node:  [nodejs.org](https://nodejs.org/download/)
  + Installing node:  [github.com/joyent/node/wiki/Installing-Node.js-via-package-manager](https://github.com/joyent/node/wiki/Installing-Node.js-via-package-manager)

2. Install LESS: 

    ```
    npm install -g less
    ```

   Full instructions can be found at the [lesscss.org](http://lesscss.org) website.  

3. Install the File Watchers IntelliJ plugin:

   From IntelliJ, go to Preferences > Plugins to search for File Watchers.  This will show that there's no local plugin, and direct you to search online.  Once you find and install it, it should do the rest from there.

   Instructions for setup in IntelliJ are at [www.jetbrains.com/idea/help/transpiling-sass-less-and-scss-to-css.html](https://www.jetbrains.com/idea/help/transpiling-sass-less-and-scss-to-css.html).

   Be sure the path is correct in Preferences > Tools > File Watchers > LESS > Program.  The less compiler (`lessc`) may need to be changed to `/usr/local/bin/lessc`.

### Testing
PlayWithMagic has test cases that emulate a browser accessing the application.  Unfortunately, the Play Framework's default browser does not support some important features in PlayWithMagic (see Issue #124), so we've selected Chrome.

#### Install Chrome and the Chrome Driver
1. Install the [Chrome browser](https://www.google.com/chrome/) in its default location.
2. Download Install the [Chrome Driver](https://sites.google.com/a/chromium.org/chromedriver/) plugin
    - It's a simple executable.  Put it somewhere in the `PATH`

#### Test the application
```
$ activator clean
$ activator test
```
or
```
$ activator "testOnly tests.TestMagicianCRUD"
```

### Code Conventions
The project's coding style is derived from [The Elements of Java Style](http://www.amazon.com/Elements-Java-Style-Reference-Library/dp/0521777682).

The project uses: 
  + Tab size:  2 spaces
  + Indent:  2 spaces
  + Continuation Indent:  4 spaces.

(In IntelliJ, these settings can be found at Preferences > Editor > Code Style)

By convention when we refer to entities in JavaDocs, we tend to capitalize them:  Magician, Set, Routine, etc.

### User Interface Conventions
#### Labels
Labels within the UI will capitalize All First Letters.  For example:
  + First Name
  + Last Name

Also, options within lists will use the same convention:
  + Fully Surrounded
  + Partially Surrounded
  + Requires Specific Angles

#### Look & Feel
The team selected a flat look-and-feel for the application as opposed to a skeuomorphic design. 

#### Navigation
As a team, we opted for a top navigation bar (over side navigation) because we felt that having the left-side real-estate would be better used for page content.

### Development Environment Notes
The application was originally developed on individual Macs.  There are no reasons why the application could not be modified from a Windows or Linux platform, but we haven't done it yet.

### Other Major Design Decisions
#### Routines Will Be Maintained by the Community
See Issue #187 Routines will be more like Wikis - maintained by the community #187
In Play With Magic, Routines will not be 'owned' by individual users. Any user can create a routine. Only administrators can delete a routine. Someday we should support wiki-like change tracking/control, but that's way down the road.

We have envisioned the notion of Renditions... which is how an individual user performs a routine. Renditions would be owned by Magicians.