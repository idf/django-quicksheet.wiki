```python
@cache_utils.cache_per_user(ttl=datetime.timedelta(minutes=30).seconds)
@login_required
def view_func(request):
  pass 
```


`cache_utils.py`: http://stackoverflow.com/questions/20146741/django-per-user-view-caching
```python
from django.core.cache import cache


def cache_per_user(ttl=None, prefix=None, cache_post=False):
    def decorator(function):
        def apply_cache(request, *args, **kwargs):
            if request.user.is_anonymous():
                user = 'anonymous'
            else:
                user = request.user.id

            if prefix:
                CACHE_KEY = '%s_%s' % (prefix, user)
            else:
                CACHE_KEY = 'view_cache:%s' % (
                    _cache_get_key(function.__name__, user, *args, **kwargs))

            if not cache_post and request.method == 'POST':
                can_cache = False
            else:
                can_cache = True

            if can_cache:
                response = cache.get(CACHE_KEY, None)
            else:
                response = None

            if not response:
                response = function(request, *args, **kwargs)
                if can_cache:
                    cache.set(CACHE_KEY, response, ttl)
            return response
        return apply_cache
    return decorator


def clean(cache_prefix, user_id):
  # Note: This deletes all cache based on a wildcard pattern matching the
  # prefix of view_cache:cache_prefix:<user_id>*"
  CACHE_KEY = 'view_cache:%s*' % _cache_get_key(cache_prefix, user_id)

  # DummyCache backend does not have delete_pattern.
  if hasattr(cache, 'delete_pattern'):
    cache.delete_pattern(CACHE_KEY)


def _cache_get_key(*args, **kwargs):
    serialize = []
    for arg in args:
        serialize.append(str(arg))
    for key, arg in kwargs.items():
        serialize.append(str(key))
        serialize.append(str(arg))
    return ":".join(serialise)
```