# Atomic update
Basics:
```
.update(<filed>=<value>)
```

Self-increment needs to use atomic transaction:
```
with transaction.atomic():
  count = Count.objects.select_for_update().get(id=id)
  count.val += 1
  count.save()
```
Or use the method decorator:
```
@transaction.atomic
def view_func(request):
  pass
```