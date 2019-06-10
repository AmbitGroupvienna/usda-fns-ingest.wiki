# Cloud.gov setup

These instructions were adapted from [Django-Data-Ingest Cloud.gov setup page](https://github.com/18F/django-data-ingest/blob/master/docs/cloud.gov.md).  This shows how it was set up originally.

Please note that this is an example of how you can deploy to [cloud.gov](https://cloud.gov/).  There are other ways that may fit better for your deployment pipeline.  Please refer to [cloud.gov documentation](https://cloud.gov/docs/) for other ways.

In your `usda-fns-ingest/usda_fns_ingestor/usda_fns_ingestor/settings.py`:

- Use the following `DATABASE`:

```python
import dj_database_url

DATABASES = {'default': dj_database_url.config(
    default='postgres:///usda_fns_ingestor')}
```

- Add `ALLOWED_HOST`.
```python
ALLOWED_HOSTS = [
    'localhost',
    '127.0.0.1',
    '.cloud.gov',
]
```

- Specify the `STATIC_ROOT`.

```python
STATIC_ROOT = os.path.join(BASE_DIR, 'staticfiles')
```

Generate a `requirements.txt` file from the `Pipfile.lock` in your base directory.  Run the following from the shell in your base directory.

**Please note that**, this setup requires the use of `requirements.txt` and not the `Pipfile` or `Pipfile.lock`.  So if you changed dependencies in `Pipfile` or `Pipfile.lock`, this needs to be re-run to get the latest dependencies.

```bash
pipenv lock -r > requirements.txt
```

Specify the version of python you are running in a `runtime.txt` file in your base directory.  In our case, we are running 3.6.
```bash
python-3.6.x
```

Create a `manifest.yml` file in `usda-fns-ingest/usda_fns_ingestor` directory.  This specified the application name, the stack, and the database name we are using.
```yml
applications:
- name: usda-fns-ingestor
  stack: cflinuxfs3
  services:
   - usda-fns-ingestor-db
```

Create a `run.sh` file in your `usda-fns-ingest/usda_fns_ingestor` directory with the following information.  The arguments of `create_user` method is the username, email address, and password respectively.  You can make use of environment variables for each of these arguments to prevent exposing these information.  Please **do not** post passwords publicly.
```bash
python manage.py migrate
python manage.py shell -c "from django.contrib.auth.models import User; User.objects.create_user('user1', 'user1@example.gov', 'password')"
python manage.py shell -c "from django.contrib.auth.models import User; User.objects.create_user('user2', 'user2@example.gov', 'password')"
python manage.py shell -c "from django.contrib.auth.models import User; User.objects.create_user('user3', 'user3@example.gov', 'password')"
python manage.py runserver 0.0.0.0:8080
```

Create a `Procfile` file in `usda-fns-ingest/usda_fns_ingestor` directory with the following information.  This file will run when deployed.
```bash
web: ./run.sh
```

On cloud.gov, you will need to create a service instance for your database, which will be a psql service.  For more information on how to do it, refer to [managed services documentation](https://cloud.gov/docs/apps/managed-services/).

Once everything is in place, you can push the application to cloud.gov.  You will first need to log into cloud.gov and go to your org and space.  If you ever need to re-deploy your application, you can also use this command from `usda-fns-ingest/usda_fns_ingestor`.  See [deployment documentation](https://cloud.gov/docs/apps/deployment/) on cloud.gov for more details.

```bash
cf push usda-fns-ingestor
```