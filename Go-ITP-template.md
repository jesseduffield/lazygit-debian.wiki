Replace every `<*>` with appropriate informations.

```
From: "<FULL_NAME>" <<EMAIL>>
To: submit@bugs.debian.org
Subject: ITP: <PACKAGE_NAME> -- <PACKAGE_SHORT_DESCRIPTION>
Content-Type: text/plain; charset=utf-8
Content-Transfer-Encoding: 8bit
X-Debbugs-CC: debian-devel@lists.debian.org, debian-go@lists.debian.org

Package: wnpp
Severity: wishlist
Owner: <FULL_NAME> <<EMAIL>>

* Package name    : <PACKAGE_NAME>
  Version         : <PACKAGE_VERSION>
  Upstream Author : <UPSTREAM_AUTHOR_FULL_NAME>
* URL             : <UPSTREAM_URL>
* License         : <PACKAGE_LICENSE>
  Programming Lang: Go
  Description     : <PACKAGE_SHORT_DESCRIPTION>

 <PACKAGE_LONG_DESCRIPTION>

This package is in the dependency tree of Lazygit (#908894)
```