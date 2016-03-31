# Advanced query
Query with IN `__in` and NOT IN `.exclude()` and INNER JOIN `select_related`
```py
ret = A.objects.filter(
    attr1__in=lst).exclude(
    attr2__in=B.objects.filter(
        user=user).select_related('A').values('A__attr2')
)
```

**select_related** can following multiple FK as multiple INNER JOIN
```py
A.objects.all().select_related('B').select_related('B__C')
```

# Atomic update
Basics:
```python
.update(<filed>=<value>)
```

Self-increment needs to use atomic transaction:
```python 
from django.db import transaction


with transaction.atomic():
  count = Count.objects.select_for_update().get(id=id)
  count.val += 1
  count.save()
```

Or use the method decorator:
```python
@transaction.atomic
def view_func(request):
  pass
```

Atomic blocks can be nested. In this case, when an inner block completes successfully, its effects can still be rolled back if an exception is raised in the outer block at a later point.