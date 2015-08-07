`python manage.py syncdb` is deprecated.

If change existing models or add new models:
```
python manage.py makemigrations
python manage.py migrate
```


Sync two tables:

Write script. 

# Backward Migration 
http://stackoverflow.com/questions/5814190/backwards-migration-with-django-south

# Data Migration
**Data Migration** https://docs.djangoproject.com/en/1.8/topics/migrations/#data-migrations  
**Bulk Create** https://docs.djangoproject.com/en/1.8/ref/models/querysets/#bulk-create  
**Transaction** http://voorloopnul.com/blog/doing-bulk-update-and-bulk-create-with-django-orm/  

