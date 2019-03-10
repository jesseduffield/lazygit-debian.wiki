Replace `debian/watch` content with this:

```
version=4
opts="mode=git, pgpmode=none" \
  https://github.com/<USER>/<REPOSITORY>/ \
  HEAD
```
