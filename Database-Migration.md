`python manage.py syncdb` is deprecated.

If change existing models or add new models:
```
python manage.py makemigrations
python manage.py migrate
```

Migrate to previous version (e.g. undo a migration)
```sh
python manage.py migrate <app_name> 0001
```


Sync two tables:

Write script. 

# Backward Migration 
http://stackoverflow.com/questions/5814190/backwards-migration-with-django-south

# Data Migration
**Data Migration** https://docs.djangoproject.com/en/1.8/topics/migrations/#data-migrations  
**Bulk Create** https://docs.djangoproject.com/en/1.8/ref/models/querysets/#bulk-create  
**Transaction** http://voorloopnul.com/blog/doing-bulk-update-and-bulk-create-with-django-orm/  

# Large Table Iteration, Avoid MemoryError
Iterate through large table and bulk creation are memory hungry. Multiple errors:

1. process killed by OS
1. MemoryError exception in Django

http://stackoverflow.com/questions/14144408/memory-efficient-constant-and-speed-optimized-iteration-over-a-large-table-in

**Rule of Thumb**: Use **RAW SQL** for server-side cursor. 

Object-relational mapping frameworks remove a lot of grunt work, but can become a problem of their own when people try too hard to ignore the database and query performance suffers.

# Recover Dropped Tables
Accidentally Dropped One Table. How To Recover It?
```
python manage.py sqlmigrate <app_name> 0001 | python manage.py dbshell
```

# Reset
```
./manage.py migrate --fake <app-name> zero
```

# Go to version:
```
./manage.py migrate --fake <app-name> 0001
```