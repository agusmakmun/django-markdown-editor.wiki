Welcome to the **Martor** wiki. The full documentation lives at **https://django-markdown-editor.readthedocs.io/**.

## Create custom uploader

> The custom uploader guide moved to the documentation, so it stays tested with the current Django versions:
> **[Custom Uploader guide](https://django-markdown-editor.readthedocs.io/en/latest/examples/custom-uploader.html)**

The old example on this page no longer works on Django 4.0+ (`ugettext_lazy`, `request.is_ajax()` and
`url()` were removed) and only checked the browser-sent content type, which can be faked. The new guide:

- works with Django 4.2+ and any storage backend (`MEDIA_ROOT`, S3, Google Cloud Storage, ...)
- checks that the file really is an image (with Pillow) and saves it under a random name
- shows the error message to the user when an upload is refused

In short: set `MARTOR_UPLOAD_URL = "/api/uploader/"` and add a view that saves
`request.FILES["markdown-image-upload"]` and returns
`{"status": 200, "link": "<image url>", "name": "<file name>"}`.
Images pasted from the clipboard use the same view.

## Pages

- [Custom css admin django](Custom-css-admin-django)
- [Custom the emojis](Custom-the-emojis)
- [Custom the user mentions](Custom-the-user-mentions)
- [Useful Functions](Useful-Functions)
