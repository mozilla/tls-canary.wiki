The following cheat sheet assumes that the TLS Canary repo is cloned locally and the package installed with `pip install -e .[dev]`.

# Running tests
```bash
$ python setup.py test  # What Travis.CI runs
$ nosetests -sv  # more flexible
$ nosetests -sv -e zz  # excludes the long-running integration tests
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
