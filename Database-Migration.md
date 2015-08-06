Initialize DB:
```
python manage.py syncdb 
```

If change existing models:
```
python manage.py makemigrations
python manage.py migrate
```

If only add new models:
```
python manage.py syncdb
```

Sync two tables:

Write script. 