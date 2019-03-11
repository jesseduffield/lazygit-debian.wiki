# Packaging guide for newcomer

## Differences (for experienced)

For new packages, we have to follow the "new workflow" from Go Packaging Team, please read and follow https://go-team.pages.debian.net/workflow-changes.html .

With **old workflow**, we use `dh-make-golang` and `pristine-tar` for managing packages. With **new workflow**, we use `dh-make-golang` only for making a template, and `git` for managing packages.

## Step for initial packaging

Let's say we're packaging `github.com/flynn/json5`. This package is a library.

### Package naming

- For library:
    - Package name: `golang-github-flynn-json5-dev`
    - Salsa repo name: `golang-github-flynn-json5`
- For executable:
    - Package name: `json5`
    - Salsa repo name:`json5`
- See also: https://go-team.pages.debian.net/packaging.html#_naming_conventions_2

### Tagging

- If upstream does not have version tag or [upstream source should modified](https://wiki.debian.org/DebianMentorsFaq#What_does_.2BIBw-dfsg.2BIB0_or_.2BIBw-ds.2BIB0_in_the_version_string_mean.3F):
    - Create a tag to specify the version. Format is `upstream/<UPSTREAM_VERSION>`.

- If upstream does have version tag:
    - Use upstream's version.
    - Edit `debian/gbp.conf` and add `upstream-tag` rule in `[DEFAULT]` section:
        ```
        [DEFAULT]
        upstream-tag = v%(version)s
        ```
    - See also [DEP-14](https://dep-team.pages.debian.net/deps/dep14/), **Version mangling**.

- For debian releases, DD will add the tag `debian/<DEBIAN_VERSION>` before upload or during review. Do not tag `debian/<DEBIAN_VERSION>` ourselves.

### Start from scratch

1. Make a `debian` directory template using `dh-make-golang`:
    ```bash
    dh-make-golang -type library github.com/flynn/json5 # If the package is executable, remove '-type library'.
    cd golang-github-flynn-json5
    tar -Jvzf ../debian.tar.xz debian/
    cd ..
    rm -rf golang-github-flynn-json5
    ```

2. Start new:
    ```bash
    mkdir golang-github-flynn-json5
    cd golang-github-flynn-json5
    ```

3. Initial upstream pull to branch `upstream`:
    ```bash
    git init
    git checkout -b upstream
    git remote add github-flynn https://github.com/flynn/json5.git
    git pull github-flynn master
    ```

4. Extract template to branch `debian/sid`:
    ```bash
    git checkout -b debian/sid
    tar xvf ../debian.tar.gz
    git add debian
    git commit      # Initial commit for Debian release
    ```

5. Do the packaging
    1. Edit the files in `debian/` directory.
    2. Tag the HEAD of branch `upstream`. (Read the [Tagging](#Tagging) above)
    3. Check with `lintian` and make the package lintian-clean.
    4. `dch -r` to mark `d/changelog` for release.


6. Push to team repo
    - **In Go team repo, we cannot do `force-push` or remove branches/tags. Be careful before upload to team repo.**
    ```bash
    # Create Salsa repository
    dh-make-golang create-salsa-project golang-github-flynn-json5
    git remote add salsa-go-team git@salsa.debian.org:go-team/packages/golang-github-flynn-json5.git

    # Push branch 'debian/sid' to Salsa
    git checkout debian/sid
    git push salsa-go-team debian/sid
    git push salsa-go-team debian/sid --tags

    # Push branch 'upstream' to Salsa
    git checkout upstream
    git push salsa-go-team upstream
    git push salsa-go-team upstream --tags

    # Get back to workspace
    git checkout debian/sid
    ```