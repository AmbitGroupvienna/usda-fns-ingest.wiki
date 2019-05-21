To start development, clone this repository:

```bash
~$ git clone https://github.com/18F/usda-fns-ingest.git
```

You will need to install [Python 3.6](http://www.python.org/)

Install development dependencies using [Pipenv](http://docs.python-guide.org/en/latest/dev/virtualenvs/):

```bash
~$ pipenv install --dev
```

This tool makes use of the [django-data-ingest](https://github.com/18F/django-data-ingest) tool, if you also are developing that tool at the same time, you will need to have a local copy of it.  You can then install and point to the local copy so the changes you make there will reflect on this tool immediately.

```bash
~$ pipenv install -d -e <path to django-data-ingest>
```

You can then activate the Python virtual environment:

```bash
~$ pipenv shell
```
