Martor adds [`martor/css/martor-admin.min.css`](https://github.com/agusmakmun/django-markdown-editor/blob/master/martor/static/martor/css/martor-admin.css)
to every editor while `MARTOR_ENABLE_ADMIN_CSS = True` (the default). It fixes conflicts between the
theme CSS (Bootstrap, Semantic UI, Tailwind) and the Django admin, and makes the editor follow the
admin's light/dark theme (both the OS setting and the admin's theme toggle).

**Using a custom admin theme** (e.g. django-grappelli, django-jazzmin) **and the admin looks broken?**
Turn it off and style the editor yourself:

```python
# settings.py
MARTOR_ENABLE_ADMIN_CSS = False
```

**Want different colours?** The editor and the rendered preview use Django's admin CSS variables
(`--body-bg`, `--body-fg`, `--border-color`, `--link-fg`, ...). Override them in your own CSS instead
of editing martor's files, they also work outside the admin. See the
[theming section of the README](https://github.com/agusmakmun/django-markdown-editor#readme).
