## Deploying locally

You'll need to install [PostgreSQL](https://www.postgresql.org/), then:

```bash
~$ createdb usda_fns_ingestor
~$ cd usda_fns_ingestor
~$ python manage.py runserver
```

You can use other PostgreSQL configurations (database name, user, require a password, etc); just `export DATABASE_URL=<database url>`. See [dj-database-url](https://github.com/kennethreitz/dj-database-url)

Then you can access the system at 
[http://localhost:8000/data_ingest/](http://localhost:8000/data_ingest/)

## Deploying to cloud.gov 

Once [logged into a cloud.gov workspace](https://cloud.gov/docs/apps/deployment/),
you can 

```bash
~$ cd usda_fns_ingestor
~$ cf create-service aws-rds shared-psql usda-fns-ingestor-db
~$ cf push
```

Other CloudFoundry platforms and Heroku should work similarly, though different plans may be available (see `cf marketplace`)