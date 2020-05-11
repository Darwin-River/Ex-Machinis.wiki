This page provides the procedure for migrating development server updates to the production server.

## Step 1: Backup everything on the production server

Before going forward, we MUST generate backups for both the database and DB game engine files on the production server.


### Backup the Game and Event Engines

First, login as the forth user and stop the system from running with the following command:

```
stop_system.sh
```

Then, go to the user's home and backup whole platform folder:

```
cd $HOME
cp -R game-engine game-engine.bk.YYMMDD
```

This way we will have a copy of the current game folders in case of a disaster.

### Backup the website

Go to the var directory on the production server as the root user and create a copy of the www directory:

```
cd var
cp -R game-engine www.bk.YYMMDD
```

### Backup the database

To backup DB at production server, execute the following commands at command line as forth/root user:

```
export DB_USER=root
export DB_NAME=exmachinis
export DB_PASSWORD=[Insert password]
mysqldump --no-data -u $DB_USER -p$DB_PASSWORD $DB_NAME > $PLAT_HOME/tmp/exmachinis_model_backup_YYMMDD.sql
mysqldump --no-create-info -u $DB_USER -p$DB_PASSWORD $DB_NAME > $PLAT_HOME/tmp/exmachinis_data_backup_YYMMDD.sql

mysqldump -u $DB_USER -p$DB_PASSWORD $DB_NAME resources > $PLAT_HOME/tmp/exmachinis_resources_backup_YYMMDD.sql
mysqldump -u $DB_USER -p$DB_PASSWORD $DB_NAME agents > $PLAT_HOME/tmp/exmachinis_agents_backup_YYMMDD.sql
mysqldump -u $DB_USER -p$DB_PASSWORD $DB_NAME commands > $PLAT_HOME/tmp/exmachinis_commands_backup_YYMMDD.sql
mysqldump -u $DB_USER -p$DB_PASSWORD $DB_NAME companies > $PLAT_HOME/tmp/exmachinis_companies_backup_YYMMDD.sql
mysqldump -u $DB_USER -p$DB_PASSWORD $DB_NAME migrations > $PLAT_HOME/tmp/exmachinis_migrations_backup_YYMMDD.sql
mysqldump -u $DB_USER -p$DB_PASSWORD $DB_NAME password_resets > $PLAT_HOME/tmp/exmachinis_password_resets_backup_YYMMDD.sql
mysqldump -u $DB_USER -p$DB_PASSWORD $DB_NAME users > $PLAT_HOME/tmp/exmachinis_users_backup_YYMMDD.sql
```


## Step 2: Migrate the files to the development server

### Migrate the Game and Events Engines

The best way to migrate the Game and Events Engines is to only copy over those elements that you know have changed. This way, you minimize the risk of altering any of the server-specific parameters in the script and env files.

Most likely, the two game engine binaries are the only ones that will need to be moved:

**/home/forth/game-engine/bin/game-engine**
**/home/forth/game-engine/bin/events-engine**

To accomplish this, run sftp from **/home/forth/game-engine/bin** on the advolition.com server:

```
[forth@advolition] # sftp forth@45.55.171.135    (SFTP session to Ex-Machinis)
forth@45.55.171.135's password:  xxxxxxxxxxxx 
Connected to 45.55.171.135.

sftp> put game-engine
sftp> put events-engine
sftp> exit
```

### Check server-specific parameters

After transferring the directory, you may need to review the domain configured under the following files and update it to the suitable value. However, this will only need to be done if you altered any of these files during the migration:

**/home/forth/game-engine/conf/game-engine.conf**

Here review that the parameter **AGENTS_EMAIL_DOMAIN** has the correct value

**/home/forth/game-engine/bin/scripts/email**

Ensure that all the files in this directory contain the correct domain configuration.  Be sure to check out the following file, as it sets up a link to the server-specific email handler:

**/home/forth/game-engine/bin/scripts/start_email_handler.sh**

Also, confirm that the .env file references the correct server if there is a chance that this might have changed.

### Migrate the website

This can be accomplished by going to the var/www on the development server and transferring the following var/www directories to the production server:

- app
- bootstrap
- config
- database
- html
- resources
- routes
- tests
- storage *
- node_modules *
- vendor *

\* Take a long time to transfer.

```
[forth@advolition] # sftp root@45.55.171.135    (SFTP session to Ex-Machinis)
forth@45.55.171.135's password:  xxxxxxxxxxxx 
Connected to 45.55.171.135.

sftp> cd var (go to the var directory on the production server)
sftp> put -R app (-R recursive with overwrite, -r recursive without overwrite)
sftp> put -R bootstrap (etc...)
sftp> exit
```

#### An alternate approach
Fernando suggested the following process for updating the website:

Copy everything except the .env file, the node_modules folder and the vendor folder from one side to the other (the last two are taken out just because they are heavy). Then, from the console in the root folder, run composer update (in case PHP packages were added) and npm update (in case there were Javascript changes), and then npm run prod to re-build the app.js.

### Migrate the database

(THIS SECTION STILL NEEDS WORK)

This section describes the changes required to migrate the existing tables at the exmachinis.com production server to the new model:

- Create a fresh DB
- Insert old users data into new DB

At the advolition development server, grab only those DB tables that have changed since the last migration:

```
export DB_USER=root
export DB_PASSWORD=[Insert Password]
export DB_NAME=exmachinis
mysqldump -u $DB_USER -p$DB_PASSWORD $DB_NAME protocols > advolition_protocols_update.sql

mysqldump --no-data -u $DB_USER -p$DB_PASSWORD $DB_NAME > advolition_model_YYMMDD.sql
mysqldump --no-create-info -u $DB_USER -p$DB_PASSWORD $DB_NAME > advolition_data_YYMMDD.sql
```

Import the modified tables into exmachinis server:
```
[forth@advolition] # sftp forth@45.55.171.135    (SFTP session to Ex-Machinis)
forth@45.55.171.135's password:  xxxxxxxxxxxx  (I can provide it if you do not have this)
Connected to 45.55.171.135.
sftp> cd game-engine/tmp
sftp> put advolition_protocols_update.sql
sftp> put advolition_queries_update.sql
sftp> exit
```
Import the new model into exmachinis server:

```
export DB_USER=root
export DB_PASSWORD=[Insert Password]
mysql -u $DB_USER -p$DB_PASSWORD < advolition_protocols_update.sql
```
Run the following command from the exmachinis server:

```
export DB_USER=root
export DB_PASSWORD=c20e5596eee9bf8519074ad62f51b0eaa5a415e805efa4b9
mysql -u $DB_USER -p$DB_PASSWORD exmachinis < advolition_data_YYMMDD.sql
```
