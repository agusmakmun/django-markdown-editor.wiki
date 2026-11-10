Functions to find the images and mentioned usernames in martor's markdown content.

1. `markdown_find_images` returns the image urls in the markdown content.
2. `markdown_find_mentions` returns the mentioned usernames, e.g. to notify the users mentioned in a
   post or comment (like StackOverflow).

`markdown_find_mentions` uses BeautifulSoup, which isn't a martor dependency: `pip install beautifulsoup4`.

```python
import re

from bs4 import BeautifulSoup

from martor.utils import markdownify


def markdown_find_images(markdown_text):
    """
    Return the list of image urls in `markdown_text`.

    Example:
        Hello ![title](/path/to/image.png)
    Image types: jpeg, jpg, png, gif
    Demo: https://regex101.com/r/uc3XfV/1
    """
    pattern = r"[^(\s]+\.(?:jpeg|jpg|png|gif)(?=\))"
    return re.findall(pattern, markdown_text)


def markdown_find_mentions(markdown_text):
    """
    Return the list of usernames mentioned in `markdown_text` (`@[username]`).
    Only existing, active users are returned: martor only links those.
    """
    html = markdownify(markdown_text)
    soup = BeautifulSoup(html, "html.parser")
    return list({link.text[1:] for link in soup.find_all("a", class_="direct-mention-link")})
```
