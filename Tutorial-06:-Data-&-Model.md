## Update App_Soc/`models.py`
```python
from django.db import models


class Student(models.Model):
    matric_no = models.CharField(primary_key=True, max_length=10, verbose_name='Matric Number')
    name = models.CharField(max_length=255, verbose_name='Name')
```

## Database Migration
```
$ python3 manage.py showmigrations
$ python3 manage.py makemigrations
$ python3 manage.py makemigrations App_Soc
$ python3 manage.py migrate
```

## Create Super User
```
$ python3 manage.py createsuperuser
```


## Update App_Soc/`admin.py`
```python
from django.contrib import admin
from . models import Student


admin.site.register(Student)
```
> Then restart server


## Run
```
http://127.0.0.1:8000/admin
```

## Reverse Migration
```
$ python3 manage.py migrate App_Books 0002 (reverse)
$ python3 manage.py migrate App_Books zero (reverse all)
```

## Reset Migration
```
$ pip3 install django-reset-migrations
$ python3 manage.py migrate --fake-initial
$ python3 manage.py migrate --fake
$ python3 manage.py migrate --fake App_Books zero
```

## Error: django.db.migrations.exceptions.InconsistentMigrationHistory
1. delete all migration 000x.py
1. Delete Sqlite
1. Delete current database in MySql (drop database zhamri_db)
```
$ python3 manage.py makemigrations
$ python3 manage.py migrate
$ python3 manage.py createsuperuser
```

## Example of Database Setting in PyCharm
> Name: PKOB-sqlite  
> File: /Users/zhamri/PycharmProjects/PKOB-Project/db.sqlite3  
> URL: jdbc:sqlite:/Users/zhamri/PycharmProjects/PKOB-Project/db.sqlite3  

Test Connection Message
```
DBMS: SQLite (ver. 3.34.0)
Case sensitivity: plain=mixed, delimited=mixed
Driver: SQLite JDBC (ver. 3.34.0, JDBC2.1)
Ping: 23 ms
```

## References:

1. https://www.sqlite.org/index.html
1. https://docs.djangoproject.com/en/3.2/ref/models/fields/
1. https://simpleisbetterthancomplex.com/tutorial/2016/07/26/how-to-reset-migrations.html
1. https://docs.djangoproject.com/en/3.2/topics/migrations/
1. https://pypi.org/project/django-reset-migrations/
