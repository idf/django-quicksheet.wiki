# Class
```python
class SomeView(View):
    @transaction.atomic
    def post(self, request, *args, **kwargs):
        # your code here will be executed atomically
```
In this case, `method_decorator` isn't necessary. `method_decorator` is needed for decorators that are designed to return a function without self in the argument signature. `@transaction.atomic` doesn't care about the function signature at all; thus `@method_decorator(transaction.atomic)` isn't necessary. 