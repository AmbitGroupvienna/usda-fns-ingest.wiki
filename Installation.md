## Development

To start development, clone this repository:

	git clone https://github.com/18F/usda-fns-ingest.git

You will need to install [Python 3.6](http://www.python.org/)

Install development dependencies using [Pipenv](http://docs.python-guide.org/en/latest/dev/virtualenvs/):

	pipenv install --dev

This tool makes use of the [django-data-ingest](https://github.com/18F/django-data-ingest) tool.  We advise you fork this tool to tailor FNS specific needs (such as more logging, monitoring, security needs).  Once you have a new forked version, you will need to update Pipefile to use this copy.  You can clone a local copy of it.  You can then install and point to the local copy so the changes you make there will reflect on this tool immediately.

	pipenv install -d -e <path to django-data-ingest>

You can then activate the Python virtual environment:

	pipenv shell

You will need to update requirements.txt to reflect the correct version you are using.  This version will be the version being pushed to cloud.gov