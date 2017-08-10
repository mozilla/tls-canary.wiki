The following cheat sheet assumes that the TLS Canary repo is cloned locally and the package installed with `pip install -e .[dev]`.

# Running tests

```bash
$ python setup.py test  # What Travis.CI runs
$ nosetests -sv  # more flexible
$ nosetests -sv -e zz_  # excludes the long-running integration tests
```

# Coverage

```bash
$ nosetests --with-coverage --cover-package=tlscanary --cover-branches --cover-erase --cover-html
$ firefox coverage/index.html
```

# Code complexity analysis

This requires installing the [Radon](https://pypi.python.org/pypi/radon) package with `pip install radon`.

## Cyclomatic complexity

```bash
$ RADONFILESENCODING=utf-8 radon cc tlscanary -s
```

## Maintainability index

```bash
$ RADONFILESENCODING=utf-8 radon mi tlscanary -s
```

## LOC, LLOC, SLOC, ...

```bash
$ RADONFILESENCODING=utf-8 radon raw tlscanary -s
```

# Release process

TLS Canary is released to two services: GitHub and the official PyPI package index.

## PyPI

Put this in your *~/.pypirc*:

```INI
[distutils]
index-servers =
  pypi
  pypitest

[pypi]
repository = https://upload.pypi.org/legacy/
username = moz_tlscanary
password = ASK_CR_FOR_PASSWORD

[pypitest]
repository = https://test.pypi.org/legacy/
username = moz_tlscanary
password = ASK_CR_FOR_PASSWORD
```

 * This gives you access to two `python setup.py sdist` backends, `pypitest` for test publishing and publishing experimental packages, and `pypi` for publishing official release versions.
 * The credentials also give you access to PyPI's web interface where you can manage published package versions and *upload your PGP key used for signing packages*.
 * The config is still using PyPI's legacy API which may require updating soon.

## Publishing experimental packages to PyPI Test

```bash
python setup.py sdist upload -r pypitest
```

These are accessible via

```bash
$ pip search -i https://testpypi.python.org/pypi tlscanary
$ pip install -i https://testpypi.python.org/pypi tlscanary 
```

## Publishing official signed releases to PyPI

```bash
$ python setup.py sdist upload -r pypi --sign
```

 * Make sure that you're using a PGP key that is registered with PyPI.