[![PyPI Version](https://badge.fury.io/py/outputfile.svg)](https://badge.fury.io/py/outputfile)
[![Python Build](https://github.com/nbiotcloud/outputfile/actions/workflows/main.yml/badge.svg)](https://github.com/nbiotcloud/outputfile/actions/workflows/main.yml)
[![Documentation](https://readthedocs.org/projects/outputfile/badge/?version=stable)](https://outputfile.readthedocs.io/en/stable/?badge=stable)
[![Coverage Status](https://coveralls.io/repos/github/nbiotcloud/outputfile/badge.svg?branch=main)](https://coveralls.io/github/nbiotcloud/outputfile?branch=main)
[![python-versions](https://img.shields.io/pypi/pyversions/outputfile.svg)](https://pypi.python.org/pypi/outputfile)

# Timestamp Preserving Output File Writer

* [Documentation](https://outputfile.readthedocs.io/en/stable/)
* [PyPI](https://pypi.org/project/outputfile/)
* [Sources](https://github.com/nbiotcloud/outputfile)
* [Issues](https://github.com/nbiotcloud/outputfile/issues)

## Installation

Installing it is pretty easy:

```bash
pip install outputfile
```

## Usage
### Default
`outputfile` is a wrapper around the built-in `open` function, which preserves the
timestamp of a file, if the content did not change. This is useful for build systems, which rely on timestamps to determine if a file needs to be rebuilt.

``outputfile.open_`` behaves identical to ``open(..., mode="w")``:

    >>> from outputfile import open_, Existing
    >>> from pathlib import Path
    >>> filepath = Path('file.txt')
    >>> with open_(filepath) as file:
    ...     file.write("foo")

but the timestamp stays the same, if the file content did not change:

    >>> mtime = filepath.stat().st_mtime
    >>> with open_(filepath) as file:
    ...     file.write("foo")
    >>> mtime - filepath.stat().st_mtime
    0.0

### Check

The argument existing defines the update strategy.
Check if the file content is identical, but never overwrite anything, report FAILED if content differs.

Example:

    >>> check = Path('check.txt')
    >>> #first write - which will be checked
    >>> with open_(check) as file:
    ...     file.write("foo")
    >>> file.state.name
    'CREATED'
    >>> #same write
    >>> with open_(check, existing=Existing.CHECK) as file:
    ...     file.write("foo")
    >>> file.state.name
    'IDENTICAL'
    >>> #other write
    >>> with open_(check, existing=Existing.CHECK) as file:
    ...     file.write("bar")
    >>> file.state.name
    'FAILED'

    A missing file is also considered a failure


For other strategies for handling of existing files, check out the Documentation:
https://outputfile.readthedocs.io/en/stable/#outputfile.Existing
