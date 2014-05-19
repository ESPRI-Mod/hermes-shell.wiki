Once installed you can execute a supported shell command as follows:
```
cd YOUR_WORKING_DIRECTORY  
./prodiguer/exec.sh COMMAND_NAME COMMAND_ARG
```
**Note** - most commands will not require an argument.

## Supported commands

### help
Displays command help text.

### run-api
Launches prodiguer-api web application.  **Note** - not yet implemented.  

### run-db-install
Runs database installation. Creates & initialises 2 databases: **prodiguer** & **prodiguer_test**.  Create the following database roles:  **prodiguer_db_admin** & **prodiguer_db_user**

### run-db-backup
Backs up prodiguer databases.  **Note** - default backup location is _prodiguer/db/backups_.

### run-db-restore
Restores prodiguer databases.  **Note** - not yet implemented.

### run-db-uninstall
Uninstalls (i.e. deletes) prodiguer databases and roles.  Performs a backup prior to deletion.

### run-tests
Executes the set of prodiguer automated tests.  This command supports the following arguments so as to run specific tests:
* **all** - executes all tests.  
* **main** - executes main tests.  
* **api** - executes all api tests.  
* **api-utils-ep** - executes api endpoint tests.  
* **api-utils-ws** - executes api web-socket tests. 
* **api-metric** - executes api simulation metrics tests.  
* **cv** - executes controlled vocabulary tests.  
* **db** - executes all database tests.  
* **db-main** - executes main database tests.  
* **db-mq-hooks** - executes database message queue hook related tests.  
* **db-types** - executes database table type tests.  
* **mq** - executes all message queue tests  
* **u** - executes tests over all utility functions  
* **u-config** - executes tests over configuration utility functions  
* **u-convert** - executes tests over conversion utility functions    