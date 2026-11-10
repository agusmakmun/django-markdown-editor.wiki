# Which emojis are supported

`:name:` becomes an emoji image only for the names listed in
[`martor/extensions/emoji.py`](https://github.com/agusmakmun/django-markdown-editor/blob/master/martor/extensions/emoji.py)
(`EMOJIS`). Other names stay as text. For example `:heart:` and `:thumbsup:` work, `:smile:` and `:+1:` don't.

The images are loaded from `MARTOR_MARKDOWN_BASE_EMOJI_URL`
(default: `https://github.githubassets.com/images/icons/emoji/`), as `<base url><name>.png`.

# Host the emojis yourself

Download the images into your static files:

```python
from pathlib import Path
from urllib.request import urlretrieve

from martor.extensions.emoji import EMOJIS

emoji_dir = Path("static/emojis")
emoji_dir.mkdir(parents=True, exist_ok=True)
base_url = "https://github.githubassets.com/images/icons/emoji/"

for emoji in EMOJIS:
    filename = emoji.strip(":") + ".png"
    urlretrieve(base_url + filename, emoji_dir / filename)
    print("Downloaded:", filename)
```

Then point martor to them:

```python
# settings.py
MARTOR_MARKDOWN_BASE_EMOJI_URL = "/static/emojis/"
```

# Change the list

The list exists twice, keep both in sync:

- `martor/extensions/emoji.py` (`EMOJIS`): the names converted to images when rendering.
- `martor/static/plugins/js/emojis.min.js`: the names offered by the editor's autocomplete and emoji picker.

To use your own list without editing martor, add your own markdown extension (a copy of
`martor/extensions/emoji.py` with your `EMOJIS`) to `MARTOR_MARKDOWN_EXTENSIONS` in place of
`martor.extensions.emoji`.
