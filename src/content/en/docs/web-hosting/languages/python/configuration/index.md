---
title: Configure Python
eleventyNavigation:
  key: Configure Python
  parent: Python
---

Replace `[package]` and `[version]` with the name and version of the package to install.

## Supported versions

| |
| --- |
| 3.15 \| 3.14 \| 3.13 \| 3.12 \| 3.11 \| 3.10 \| 3.9 \| 3.8 \| 3.7 \| 3.6 \| 3.5 \| 3.4 \| 3.3 |
| 2.7 \| 2.6 \| 2.5 \| 2.4 |

You can change the default version in the administration interface, in **Environment > Python**. For example, this
version runs when you start `python`.

Versions aren't necessarily [already installed](/en/docs/web-hosting/languages/#versions).

## Error logs

Python runs behind [uWSGI](https://uwsgi-docs.readthedocs.io/en/latest/). You can view the error logs in the
`/home/[account]/admin/logs/uwsgi/[id].log` file, where [id] is the ID of your site, shown in **Web > Sites**.

The administration interface shows an extract of these logs (Logs - 📄).

## Binary to use

Always use `python` (or `/usr/bin/python`). Never use `python3`, `python2`, `python2.7`, or any other command.

To use a version of Python other than the default one, set the `PYTHON_VERSION` environment variable:

```sh
PYTHON_VERSION=2.7 python
```

In your scripts, use `/usr/bin/python` as the *shebang*:

```python
#!/usr/bin/python
```

To force a specific version of Python, use the following *shebang*:

```python
#!/usr/bin/eval PYTHON_VERSION=2.7 python
```

The other binaries included in Python (`2to3`, `pep8`, `pip`, `pydoc`, and others) work the same way.

## Environment

Your Python environment starts empty, with no preinstalled libraries other than the standard library. To install
packages, use `pip`, which is the standard Python tool:

```sh
python -m pip install [package]
```

Packages are installed in the standard `/home/[account]/.local` directory, and Python adds them to `sys.path`
automatically.

If you change the major version of Python, then you must reinstall the packages. For example, 3.5 and 3.6 are two
different major versions, but 3.5.1 and 3.5.2 have the same major version.

If you use several separate Python applications, then we recommend virtual environments, so that each application has
its own isolated environment.

With Python 3, use `venv`:

```sh
python -m venv myenv
```

With Python 2, use `virtualenv`:

```sh
virtualenv myenv
```

After you install your virtual environment, activate it with the following command:

```sh
source myenv/bin/activate
```

### Install a package

To install the latest version of a package, run the following command:

```sh
python -m pip install [package]
```

You can specify an exact version:

```sh
python -m pip install [package]==[version]
```

To install a set of packages defined in a `requirements.txt` file, run the following command:

```sh
python -m pip install -r requirements.txt
```

### Uninstall a package

```sh
python -m pip uninstall [package]
```

### Install a package with Distutils

You can install a package that uses Distutils without pip:

```sh
python setup.py install --user
```

If you use a virtual environment, then you don't need to specify `--user`.

## WSGI deployment

To make a [WSGI](https://wsgi.readthedocs.io) application available on the web, add a site in **Web > Sites** in the
administration interface:

![](images/python-wsgi.png)

* Type: choose *Python WSGI*
* Application path: the path of your WSGI application file

You can also fill in the following optional fields:

* The working directory of your application
* Environment variables to set
* A specific Python version to use
* The virtualenv directory to use

## ASGI deployment

Applications based on the [ASGI](https://asgi.readthedocs.io) standard, such as asynchronous Python frameworks, can use
the *[User program](/en/docs/web-hosting/sites/http-servers/user-program/)* site type in **Web > Sites**. The most
popular HTTP server is [Uvicorn](https://uvicorn.dev/).

![](images/user-program.png)

The HTTP server must listen on IPv6 and on the given port. For example:

* Command: `uvicorn example:app --reload --port $PORT --host $IP`

---

* [Deploy a FastAPI (asyncio)
  application](https://vincent.jousse.org/blog/fr/tech/comment-deployer-fastapi-chez-alwaysdata/): a guide in French
  written by a user of the platform
