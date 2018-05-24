## Hello World

### Set Environment

- install python

python: <http://python.org/download/>

- install pip

pipenv: <https://bootstrap.pypa.io/>

```bash
$ wget https://bootstrap.pypa.io/get-pip.py
$ python get-pip.py
```

- install pipenv

pipenv: <https://docs.pipenv.org/>

```bash
$ pip install pipenv
# install pipenv
$ pipenv --help 
# show help
$ pipenv install --three
# install python3
$ pipenv install flask
# install package flask to the virtual env
$ pipenv graph
# show packages
$ pipenv shell
# get in pipenv shell
(e)$ exit
# exit pipenv shell
$ pipenv check
# check secrity of 
$ pipenv check --style xx.py
# check pep8 of the pyfile
```

### "Hello World" Flask Application

```bash
$ mkdir microblog
$ cd microblog
$ mkdir app
$ cd app
$ touch __init__.py
```

```python
# app/__init__.py
# Flask application instance

from flask import Flask

app = Flask(__name__)

from app import routes
```
> routes模块要引入Flask对象app,为防止循环引入,在app应用里就在底部引用routes.


```python
# app/routes.py
# view

from app import app

@app.routes('/')
def index():
    return "Hello World!"
```

## templates

## webforms

## database

## user login

## profile page and avatars

## error handling

## followers

## pagination

## email support

## facelift

## dates and times

## l18n and l10n

## ajax

## a better application structure

## full-text search 
