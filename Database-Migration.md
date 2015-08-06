Initialize DB:
```
python manage.py syncdb 
```

If change existing models:
```
python manage.py makemigrations
python manage.py migrate
```

If add new models:
```
python manage.py migrate
```

Sync two tables:

Write script. 