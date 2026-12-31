# The website, made by Textsmith

How https://nottoobadsoftware.com is to look when it is made from a Textsmith document and not by Jekyll. The text,
the pictures and the settings are in the document.

    textsmith-website build <document.db> site <output folder>

- `templates/` has the pages, in [minijinja](https://docs.rs/minijinja/latest/minijinja/syntax/). Each extends
  `base.html`.
- `static/` is copied as it is. The three `index.html` files there lead on to other addresses, and `media/old/` has
  pictures that no page uses, but that others may link to.

The pages have no code from others, and no script at all: the policy in `base.html` forbids it. Pictures on other
sites can be shown.

**Not to be merged into `master` before the live site is made this way.** Jekyll makes the live site from there,
and would publish this folder as part of it.
