What to do if upstream does not provide any releases/tags and uscan is powerless?

Replace `debian/watch` content with this:

```
version=4
opts="mode=git, pgpmode=none" \
  https://github.com/<USER>/<REPOSITORY>/ \
  HEAD
```
