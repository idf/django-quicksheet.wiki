Install
```
pip install django-debug-toolbar==1.3
pip install django-debug-toolbar-template-timings==0.5.5
```
Add internal ips:
```
# Only whitelisted ips below could view debug toolbar.
INTERNAL_IPS = ('127.0.0.1', '0.0.0.0', '192.168.56.1', '192.168.1.126')
```

