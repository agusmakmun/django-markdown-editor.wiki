Here we using a custom markdown extensions to handle the user mentions.<br/>
If you see this [`martor/extensions/mention.py`](https://github.com/agusmakmun/django-markdown-editor/blob/master/martor/extensions/mention.py#L28-L29) extension, you can see below lines:

```python
if MARTOR_ENABLE_CONFIGS['mention'] == 'true':
    if username in [u.username for u in User.objects.exclude(is_active=False)]:
```

> The markdown only show if `user.is_active`, and we using `django.contrib.auth.models.User`

For other think, this very possible if you want to custom your own extension and including at `settings.py`

```
MARTOR_MARKDOWN_EXTENSIONS = [
    ....

    # your custom mention extension
    'path.to.yourmention'
]