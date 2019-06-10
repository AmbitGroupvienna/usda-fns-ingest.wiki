Once you finish the [[installation]] steps, you are ready to deploy the project.

## Deploying locally

For first time deployment, you'll need to install [PostgreSQL](https://www.postgresql.org/), create a PostgreSQL database, run the initial migrations, and create a user account.  The arguments of create_user method is the username, email address, and password respectively.  Feel free to make the necessary changes for your need:
```bash
createdb usda_fns_ingestor
cd usda_fns_ingestor
python manage.py migrate
python manage.py shell -c "from django.contrib.auth.models import User; User.objects.create_user(
    'chris', 'chris@gsa.gov', 'publicservice')"
```

You can use other PostgreSQL configurations (database name, user, require a password, etc); just `export DATABASE_URL=<database url>`. See [dj-database-url](https://github.com/kennethreitz/dj-database-url)

You can now start the local server
```bash
python manage.py runserver
```

Then you can access the system at 
[[http://localhost:8000/data_ingest/]]

## Deploying to cloud.gov 

For first time deployment, once [logged into a cloud.gov workspace](https://cloud.gov/docs/apps/deployment/),
you can create a service instance for your database:
```bash
cd usda_fns_ingestor
cf create-service aws-rds shared-psql usda-fns-ingestor-db
```

Then you are ready to push your application to cloud.gov
```bash
cf push
```

Details on which application and database to push to is specified in the `manifest.yml` file.

Other CloudFoundry platforms and Heroku should work similarly, though different plans may be available (see `cf marketplace`)

In case you would like to understand how it was originally set up, check out [[Cloud.gov setup]] instructions.  It will also help you understand how to make changes, and how to update dependencies on the platform.