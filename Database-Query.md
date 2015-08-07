# Atomic update
Basics:
```python
.update(<filed>=<value>)
```

Self-increment needs to use atomic transaction:
```python 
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