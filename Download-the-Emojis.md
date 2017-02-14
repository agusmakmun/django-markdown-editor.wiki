If you want to save the emoji icons to your local storage, you also can use with this;

```python
try:
    # python2
    from urllib import urlretrieve
except ImportError:
    # python3
    from urllib.request import urlretrieve

from draceditor.extensions.emoji import EMOJIS

emoji_path = 'emojis/' # create this folder first

for emoji in EMOJIS:
    base_url = 'https://assets-cdn.github.com/images/icons/emoji/'
    emoji_image = emoji.replace(':', '') + '.png'
    
    urlretrieve(base_url + emoji_image, emoji_path + emoji_image)
    print("Downloaded: {}".format(emoji_image))
```