Mentions are written as `@[username]` and rendered by the
[`martor/extensions/mention.py`](https://github.com/agusmakmun/django-markdown-editor/blob/master/martor/extensions/mention.py)
markdown extension. They're enabled with `"mention": "true"` in `MARTOR_ENABLE_CONFIGS`.

A mention becomes a link only when that user exists and is active:

```python
User = get_user_model()
users = User.objects.filter(
    is_active=True,
    **{getattr(User, "USERNAME_FIELD", "username"): username},
)
```

It uses `get_user_model()` and the model's `USERNAME_FIELD`, so custom user models work.

The link is `<a class="direct-mention-link" href="{MARTOR_MARKDOWN_BASE_MENTION_URL}{username}/">@username</a>`:

```python
# settings.py
MARTOR_MARKDOWN_BASE_MENTION_URL = "/profile/"  # -> /profile/<username>/ (default: "")
```

While typing, the editor suggests usernames from `MARTOR_SEARCH_USERS_URL`
(default: `/martor/search-user/`, logged-in users only, active users only).

# Custom mention extension

For other rules (e.g. a different link, or mentioning by e-mail), write your own extension based on
`martor/extensions/mention.py` and use it in place of `martor.extensions.mention`:

```python
# settings.py
MARTOR_MARKDOWN_EXTENSIONS = [
    # ... the other extensions
    "path.to.yourmention",
]
```
