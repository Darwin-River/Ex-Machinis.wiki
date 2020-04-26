# Migration steps for GAME engine

## Backup everything on the production server

Before going forward, we MUST generate backups for both: DB and game files on the production server.

Log into the exmachinis.com production server as the forth user.

### Backup DB content

To backup DB at production server, execute the following commands at command line as forth/root user:

```
export DB_USER=root
export DB_NAME=exmachinis
export DB_PASSWORD=[Insert password]
mysqldump --no-data -u $DB_USER -p$DB_PASSWORD $DB_NAME > $PLAT_HOME/tmp/exmachinis_model_backup_YYMMDD.sql
mysqldump --no-create-info -u $DB_USER -p$DB_PASSWORD $DB_NAME > $PLAT_HOME/tmp/exmachinis_data_backup_YYMMDD.sql

mysqldump -u $DB_USER -p$DB_PASSWORD $DB_NAME agents > $PLAT_HOME/tmp/exmachinis_agents_backup_YYMMDD.sql
mysqldump -u $DB_USER -p$DB_PASSWORD $DB_NAME commands > $PLAT_HOME/tmp/exmachinis_commands_backup_YYMMDD.sql
mysqldump -u $DB_USER -p$DB_PASSWORD $DB_NAME companies > $PLAT_HOME/tmp/exmachinis_companies_backup_YYMMDD.sql
mysqldump -u $DB_USER -p$DB_PASSWORD $DB_NAME migrations > $PLAT_HOME/tmp/exmachinis_migrations_backup_YYMMDD.sql
mysqldump -u $DB_USER -p$DB_PASSWORD $DB_NAME password_resets > $PLAT_HOME/tmp/exmachinis_password_resets_backup_YYMMDD.sql
mysqldump -u $DB_USER -p$DB_PASSWORD $DB_NAME users > $PLAT_HOME/tmp/exmachinis_users_backup_YYMMDD.sql
```

### Backup game files

Stop the system running as forth user:

```
stop_system.sh
```

Go to user's home and backup whole platform folder:

```
cd $HOME
cp -R game-engine game-engine.bk.YYMMDD
```

This way we will have under **game-engine.bk.YYMMDD** a copy of the current game folders in case of disaster.

## Website Migration
All of the folders to be moved for the website side would be inside the /var/www folder: 
- app
- bootstrap
- config
- database
- html
- node_modules
- resources
- routes
- storage
- tests
- vendor

No need to move the files in the root folder.

## Game and Events Engine migrations

The best way (once backup is done) to update the Game and Events Engines is just to copy whole content into the production server.

Copying the entire folder:  **/home/forth/game-engine** from the development server into the production server should work.

Do the previous step with system stopped.

Run sftp from **/home/forth** on the advolition.com server:

```
[forth@advolition] # sftp forth@45.55.171.135    (SFTP session to Ex-Machinis)
forth@45.55.171.135's password:  xxxxxxxxxxxx 
Connected to 45.55.171.135.

sftp> put -R game-engine (-R recursive with overwrite, -r recursive without overwrite)
sftp> exit
```



## DB model migration

(THIS SECTION STILL NEEDS WORK)

This section describes the changes required to migrate the existing tables at the exmachinis.com production server to the new model:

- Create a fresh DB
- Insert old users data into new DB

### Creating a fresh DB using advolition.com backup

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



### Crontab adjustements

Finally we will need to add a new crontab task added recently to run the events-engine or restart it when crashed, this step can be done as follows:

```
cd /tmp
crontab -l > crontab_tasks.txt
echo "*/1 * * * * sh -c '. /home/forth/.profile; /home/forth/game-engine/bin/scripts/start_events_engine.sh' >> /dev/null 2>&1" >> crontab_tasks.txt
crontab < crontab_tasks.txt
```


### Configuration review

We will need to review the domain configured under the following files and update it to the suitable value.

**/home/forth/game-engine/conf/game-engine.conf**

Here review that the parameter **AGENTS_EMAIL_DOMAIN** has the correct value

**/home/forth/game-engine/bin/scripts/email**

Review that all the files present at this directory contain the right domain configured

