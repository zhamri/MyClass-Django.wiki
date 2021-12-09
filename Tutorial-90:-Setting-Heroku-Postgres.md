## Get from Heroku
```commandline
Host: ec2-72-21-200.compute-1.amazonaws.com
Database: e3mgfdgqkkflfo
User: fwwzdfdufrdlqf
Port: 5432
Password: jc7c53ddfghj3a7f4e97e5be6102ertyu8c1d2d76694f99dsaqw3ce0f35eb63a
URI: postgres://fwwzdfdufrdlqf:jc7c53ddfghj3a7f4e97e5be6102ertyu8c1d2d76694f99dsaqw3ce0f35eb63a@ec2-72-21-200.compute-1.amazonaws.com:5432/d3mgfdgqkkflfo
Heroku CLI: heroku pg:psql postgresql-symmetrical-09349 --app pkob
```

## Update PKOB/settings.py
```commandline
DATABASES = {
    'default': {
        'ENGINE': 'django.db.backends.postgresql_psycopg2',
        'NAME': 'e3mgfdgqkkflfo',
        'USER': 'fwwzdfdufrdlqf',
        'PASSWORD': 'jc7c53ddfghj3a7f4e97e5be6102ertyu8c1d2d76694f99dsaqw3ce0f35eb63a',

        'HOST': 'ec2-72-21-200.compute-1.amazonaws.com',
        'PORT': '5432',
    }
}