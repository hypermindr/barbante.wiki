## Initial Setup

It is recommended to run Barbante inside a virtualenv instance. Once virtualenv is activated for the first time, just run `pip install` to resolve all dependencies. Also make sure that the project's root directory is contained in the environment variable `PYTHONPATH`. Finally, allow `nltk` to compilate a list of stop words by running:

    python -m nltk.downloader stopwords

To be able to run the tests, it is necessary to install MongoDB locally. Make sure its service is running via `sudo service mongo start`. Other than having a local MongoDB instance,

Other than setting up a MongoDB instance and pointing to it accordingly in `barbante/config/mongodb.yml` file, one should execute the Python script `barbante/scripts/ensure\_all\_idexes.py`. It will create all (initially empty) collections and indexes required by Barbante.

## Running Tests

Barbante uses [nose](//nose.readthedocs.org/en/latest/) as its test framework. To run the tests, activate virtualenv and run:

    nosetest

## Reel

Reel is the web server providing Barbante's [[REST Interface]].

    python -m barbante.server.reel

Or

    python barbante/server/reel.py


