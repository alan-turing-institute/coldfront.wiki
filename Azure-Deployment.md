# Set up a database

1. Set up an "Azure Database for PostgreSQL server". 
1. Make a note of your database server name (e.g. my-postgres.postgres.database.azure.com), your admin username and your password. 
1. [Optionally] Create a new "database" within the Postgres server (if you don't, you can use the default "postgres" database). 
1. Toggle the switch to allow connections from other Azure hosts (there are other firewall options but this is the simplest).

# Set up a web server

1. Set up an Azure "App Service".
1. Under Deployment Centre, tell it to read from, for example, the "azure" branch of this repo.
1. Choose a Python 3.8 environment.
1. Under Configuration, set the following env vars:
    * DBHOST (the server name, without the .postgres.database.azure.com)
    * DBNAME (either "postgres" or your custom db name)
    * DBPASS (the password for DBUSER)
    * DBUSER (the postgres username created previously)
    * SECRET_KEY (see [here](https://coldfront.readthedocs.io/en/latest/deploy/#configure-coldfront))
    * CENTER_NAME ("Alan Turing Institute")
    * DJANGO_SETTINGS_MODULE (`coldfront.config.settings`)
1. Choose a custom start command of `python -m gunicorn --bind=0.0.0.0 --timeout 600 --chdir coldfront config.wsgi` (see [here](https://docs.microsoft.com/en-gb/azure/app-service/configure-language-python#container-startup-process)).