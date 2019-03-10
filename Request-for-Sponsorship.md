# Request for Sponsorship

## Checklists

Here is some RFS checklists from [Ruby team](https://wiki.debian.org/Teams/Ruby/Packaging#Requesting_Sponsorship). Our packages should satisfy all the checklists before creating an RFS.

- [ ] Does my package build fine in a **clean chroot**? The easiest way to test that is using `pbuilder` or [`sbuild`](https://wiki.debian.org/sbuild). See also [pbuilder tricks](https://wiki.debian.org/Diaspora/Packaging/pbuilder).
- [ ] Is my package **lintian-clean**? If not, did I explain why it isn’t in `debian/changelog`? Note that real problems should not be hidden by lintian overrides.
- [ ] Is my **debian/watch** file correct? That file will be used by your sponsor to fetch the upstream source, so it is very important that it is correct. Please check that `uscan --download-current-version` does the right thing.
- [ ] Is the **Git repo up-to-date**? Did I commit and push my changes and tags?
- [ ] Does my package actually work? Please check in a clean chroot, it’s easy to miss some dependencies.
- [ ] Is the **test suite enabled**? are all the tests passing?

## Template

There is no common RFS template used by Go Packaging Team, here are some examples: [used by Ruby team](https://wiki.debian.org/Teams/Ruby/Packaging#Requesting_Sponsorship) and [used by mentors.debian.net](https://mentors.debian.net/sponsor/rfs-howto).

Other examples:
```
Dear Go team,

I am looking for a sponsor for the package "<PKG_NAME>".
This package is a prerequisite for upcoming package "lazygit" (#908894).

I pushed to our team's Salsa:

  https://salsa.debian.org/go-team/packages/<PKG_NAME>

Could you please reviewing/sponsoring this?
Any kind of reviews and suggestions are appreciated.
```