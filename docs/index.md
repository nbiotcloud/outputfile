[![PyPI Version](https://badge.fury.io/py/outputfile.svg)](https://badge.fury.io/py/outputfile)
[![Python Build](https://github.com/nbiotcloud/outputfile/actions/workflows/main.yml/badge.svg)](https://github.com/nbiotcloud/outputfile/actions/workflows/main.yml)
[![Documentation](https://readthedocs.org/projects/outputfile/badge/?version=stable)](https://outputfile.readthedocs.io/en/stable/)
[![Coverage Status](https://coveralls.io/repos/github/nbiotcloud/outputfile/badge.svg?branch=main)](https://coveralls.io/github/nbiotcloud/outputfile?branch=main)
[![python-versions](https://img.shields.io/pypi/pyversions/outputfile.svg)](https://pypi.python.org/pypi/outputfile)

# Timestamp Preserving Output File Writer

* [PyPI](https://pypi.org/project/outputfile/)
* [Sources](https://github.com/nbiotcloud/outputfile)
* [Issues](https://github.com/nbiotcloud/outputfile/issues)

## Installation

Installing it is pretty easy:

```bash
pip install outputfile
```

## Usage

`ouputfile` is a wrapper around the built-in `open` function, which preserves the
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
    ...     file.write("foo") # write same content
    >>> mtime - filepath.stat().st_mtime
    0.0


The ``state`` attribute details the file handling status:

    >>> otherpath = Path('other.txt')
    >>> # first write
    >>> with open_(otherpath) as file:
    ...     file.write("foo")
    >>> file.state.name
    'CREATED'
    >>> # same write
    >>> with open_(otherpath) as file:
    ...     file.write("foo")
    >>> file.state.name
    'IDENTICAL'
    >>> # other write
    >>> with open_(otherpath) as file:
    ...     file.write("bar")
    >>> file.state.name
    'UPDATED'

The argument [``existing``](#outputfile.Existing) defines the update strategy.


| ``Existing`` | ``write()`` | File Content | File Timestamp | State |
|------------- | ------- | ------------ | -------------- | ----- |
| [``Existing.KEEP_TIMESTAMP``](#outputfile.Existing.KEEP_TIMESTAMP) (Default) | new file or new content | updated | updated | ``CREATED``/``UPDATED`` |
| [``Existing.KEEP_TIMESTAMP``](#outputfile.Existing.KEEP_TIMESTAMP) (Default) | same content | up-to-date | kept | ``IDENTICAL`` |
| [``Existing.KEEP``](#outputfile.Existing.KEEP) | new file or new content | not updated | kept | ``EXISTING`` |
| [``Existing.KEEP``](#outputfile.Existing.KEEP) | same content | not updated | kept | ``EXISTING`` |
| [``Existing.OVERWRITE``](#outputfile.Existing.OVERWRITE) | new file or new content | updated | updated | ``CREATED``/``OVERWRITTEN`` |
| [``Existing.OVERWRITE``](#outputfile.Existing.OVERWRITE) | same content | updated | updated | ``OVERWRITTEN`` |
| [``Existing.CHECK``](#outputfile.Existing.CHECK) | new file or new content | not updated | kept | ``FAILED`` |
| [``Existing.CHECK``](#outputfile.Existing.CHECK) | same content | not updated | kept | ``IDENTICAL`` |
| [``Existing.ERROR``](#outputfile.Existing.ERROR) | new file | updated | kept | ``CREATED`` |
| [``Existing.ERROR``](#outputfile.Existing.ERROR) | new or same content | not updated | kept | ``CREATED`` (throws ```FileExistsError```) |


Example [``Existing.KEEP``](#outputfile.Existing.KEEP):

    >>> keep = Path('keep.txt')
    >>> # first write
    >>> with open_(keep, existing=Existing.KEEP) as file:
    ...     file.write("foo")
    >>> file.state.name
    'CREATED'
    >>> # same write
    >>> with open_(keep, existing=Existing.KEEP) as file:
    ...     file.write("foo")
    >>> file.state.name
    'EXISTING'
    >>> # other write
    >>> with open_(keep, existing=Existing.KEEP) as file:
    ...     file.write("bar")
    >>> file.state.name
    'EXISTING'

Example [``Existing.OVERWRITE``](#outputfile.Existing.OVERWRITE):

    >>> overwrite = Path('overwrite.txt')
    >>> # first write
    >>> with open_(overwrite, existing=Existing.OVERWRITE) as file:
    ...     file.write("foo")
    >>> file.state.name
    'CREATED'
    >>> # same write
    >>> with open_(overwrite, existing=Existing.OVERWRITE) as file:
    ...     file.write("foo")
    >>> file.state.name
    'OVERWRITTEN'
    >>> # other write
    >>> with open_(overwrite, existing=Existing.OVERWRITE) as file:
    ...     file.write("bar")
    >>> file.state.name
    'OVERWRITTEN'

Example [``Existing.CHECK``](#outputfile.Existing.CHECK):

    >>> check = Path('check.txt')
    >>> # first write - which will be checked
    >>> with open_(check) as file:
    ...     file.write("foo")
    >>> file.state.name
    'CREATED'
    >>> # same write
    >>> with open_(check, existing=Existing.CHECK) as file:
    ...     file.write("foo")
    >>> file.state.name
    'IDENTICAL'
    >>> # other write
    >>> with open_(check, existing=Existing.CHECK) as file:
    ...     file.write("bar")
    >>> file.state.name
    'FAILED'

    A missing file is also considered a failure:

    >>> check = Path('missing.txt')
    >>> with open_(check, existing=Existing.CHECK) as file:
    ...     file.write("foo")
    >>> file.state.name
    'FAILED'

Example [``Existing.ERROR``](#outputfile.Existing.ERROR):

    >>> error = Path('error.txt')
    >>> # first create the file - this should succeed
    >>> with open_(error, existing=Existing.ERROR) as file:
    ...     file.write("foo")
    >>> file.state.name
    'CREATED'
    >>> # now try to write again - this is supposed to fail
    >>> # the operation will throw an error and keeps the state as CREATED
    >>> try:
    ...    with open_(error, existing=Existing.ERROR):
    ...         file.write("bar")
    ... except FileExistsError:
    ...     pass
    >>> file.state.name
    'CREATED'

## API

::: outputfile
