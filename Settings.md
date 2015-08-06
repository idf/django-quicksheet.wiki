1. `settings` folder
1. `__init__.py` stores common settings
1. `<server_name>.py` stores server specific settings
1. `active.py` stores which settings to activate

`active.py`:
```python
# This file denotes which environment we're in.
# For example, local development environment:
# from settings.local import *

from settings.secret import *
from settings.local import *
```
The `active.py` is usually committed but untracked in version control system, enabled by `git update-index --assume-unchanged path/to/file`

`manage.py`:
```python
if __name__ == "__main__":
    os.environ.setdefault("DJANGO_SETTINGS_MODULE", "settings.active")
    from django.core.management import execute_from_command_line
    execute_from_command_line(sys.argv)
```

When import the settings, use `from django.conf import settings`
It will automatically choose the active settings for the correct environment.