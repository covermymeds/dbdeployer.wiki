# Dependencies

### Bash Environment

DBdeployer is written entirely as a bash shell script, therefore Bash is a requirement to run it. Initially for Windows servers we were using DBdeployer through cygwin and we had success with that, but do not actively support this implementation. We have not tested DBdeployer with other shells.

### Microsoft Sql Server 

If you are using DBdeployer to manage mssql, it will use sqlcmd to deploy to the sql server. Sqlcmd is a licensed Microsoft product and can not be packaged with DBdeployer. If you are using DBdeployer with cygwin, you can use the sqlcmd program available from Windows. If you are using Linux, you will need to download sqlcmd for linux at http://www.microsoft.com/en-us/download/details.aspx?id=28160

Additionally, there are a few bugs that we have found with the sqlcmd program running on Linux. Since we do our deployments from Linux, we carefully document these issues and develop workarounds for them.

### Postgresql

If you are using DBdeployer to manage Postgres, we use the psql client program.

# Software Installation

Currently we do not have any rpm's available. To deploy you can download a tagged version or clone our repo. Once you have the repo downloaded, you can run the installation script as root or with appropriate sudo permissions.

```
./dbdeployer_install.sh
```

This installs all of the files to their appropriate locations on the filesystem. The installer does not actually setup your tracking database as it is unaware of what type of database platform you are planning to use with DBdeployer.

Once the software is installed, you must create a "deployments" database on the server you wish to track database deployments. You must also create a user to manage the deployments or use an existing user. This user should be a superuser in the database if you would like to utilize all of the features of DBdeployer (DBdeployer can drop databases, create databases, and should be able to connect to all databases with full permissions to manage deployments). We recommend a database name of "deployments" as that is what we use for our default value. If you choose another database name you will have to update it in the `/etc/dbdeployer/config.sh` file.

Once the deployments database is created and you have an appropriate user to connect to it, we can deploy the appropriate schema for your database server type to it with DBdeployer.

```
# example Postgres
dbdeployer -D /var/lib/dbdeployer -d deployments -e postgres -u

# example mssql
dbdeployer -D /var/lib/dbdeployer -d deployments -e mssql -u
```

Explanation of flags:
the `-D` flag denotes the directory we want to use as the source for our databases. The `-d` denotes the name of the database to deploy, and the `-e` denotes the "environment" we are deploying. We are actually overloading the functionality of the server environments for the deployments database to contain the sql specific to our database server types. The `-u` flag specifies to bring the database up to date with all of the files that it has that are not yet deployed. You could see what files will be deployed by substituting the `-u` with a `-r` which is the report flag.

The above examples assume that you have things setup to use an already authenticated user. If this is not the case, you can type `dbdeployer -h` for the help to see flags that you can use to set username, password, host, and port.

Your deployment tracking database is now up to date and you should be able to deploy your databases and updates to your databases with DBdeployer going forward.
