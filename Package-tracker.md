# Package tracker


## Dependency graph
![lazygit-dependencies](https://github.com/jesseduffield/lazygit-debian/raw/master/deps-graph/exported/20190311.png)
https://github.com/jesseduffield/lazygit-debian/raw/master/deps-graph/exported/20190311.png


## Packaging step
- First, finish all the leaf dependencies. (tgz, go-billy.v4, ...)
- When the leaf (or leaves) uploaded to main, start package its parent. (go-git.v4, minimist, ...)
- Recursion.
- NOTE: Until 12/4 (buster release date; [during freeze](https://release.debian.org/buster/freeze_policy.html)), no packages will be uploaded to main.


## Packaging status

| Go package name | Debian package name[1] | Assignee | (wnpp\|tracker\|packages)[2] | ITP[3] | Done Packaging | RFS | Salsa Repository | Note |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| github.com/spkg/bom                   | golang-github-spkg-bom-dev | @dawidd6 | [ ] | [#924259](https://bugs.debian.org/924259) | [x] | [x] | https://salsa.debian.org/go-team/packages/golang-github-spkg-bom/ |   |
| github.com/badgerodon/collections     |   | @ | [ ] | # | [ ] | [ ] |   | Set two `Package` in d/control: `golang-github-golang-collections-collections-dev` and `golang-githb-badgerodon-collections-dev`. (lazygit uses the former) |
| github.com/jesseduffield/gocui        |   | @jmkim | [ ] | # | [ ] | [ ] |   |   |
| github.com/jesseduffield/go-getter    |   | @jmkim | [ ] | # | [ ] | [ ] |   | includes executable |
| github.com/cloudfoundry/jibber_jabber |   | @ | [ ] | # | [ ] | [ ] |   |   |
| github.com/jesseduffield/pty          |   | @jmkim | [ ] | # | [ ] | [ ] |   |   |
| github.com/jesseduffield/termbox-go   |   | @jmkim | [ ] | # | [ ] | [ ] |   |   |
| github.com/stvp/roll                  |   | @ | [ ] | # | [ ] | [ ] |   |   |
| github.com/heroku/rollrus             |   | @ | [ ] | # | [ ] | [ ] |   |   |
| github.com/hashicorp/go-safetemp      |   | @nightwarrior-xxx | [ ] | # | [ ] | [ ] |   |   |
| github.com/src-d/gcfg                 |   | @ | [ ] | # | [ ] | [ ] |   |   |
| github.com/jbenet/go-context          |   | @ | [ ] | # | [ ] | [ ] |   |   |
| github.com/emirpasic/gods             |   | @ | [ ] | # | [ ] | [ ] |   |   |
| github.com/kevinburke/ssh_config      |   | @dawidd6 | [ ] | #924618 | [x] | [x] | https://salsa.debian.org/go-team/packages/golang-github-kevinburke-ssh-config |   |
| github.com/anmitsu/go-shlex           |   | @dawidd6 | [ ] | # | [ ] | [ ] |   |   |
| github.com/gliderlabs/ssh             |   | @ | [ ] | # | [ ] | [ ] |   |   |
| gopkg.in/src-d/go-billy.v4            |   | @ | [ ] | # | [ ] | [ ] |   |   |
| github.com/alcortesm/tgz              |   | @dawidd6 | [ ] | # | [ ] | [ ] |   |   |
| gopkg.in/src-d/go-git-fixtures.v3     |   | @ | [ ] | # | [ ] | [ ] |   | circular dependencies |
| gopkg.in/src-d/go-git.v4              |   | @ | [ ] | # | [ ] | [ ] |   | includes executable / circular dependencies |
| github.com/gokyle/fswatch             | golang-github-gokyle-fswatch-dev | @jmkim | [x] | [#924274](https://bugs.debian.org/924274) | [x] | [x] | https://salsa.debian.org/go-team/packages/golang-github-gokyle-fswatch | includes executable |
| github.com/MichaelTJones/walk         |   | @dawidd6 | [ ] | # | [ ] | [ ] |   |   |
| github.com/nozzle/throttler           |   | @dawidd6 | [ ] | # | [ ] | [ ] |   |   |
| github.com/mgutz/to                   |   | @dawidd6 | [ ] | # | [ ] | [ ] |   |   |
| github.com/mgutz/minimist             |   | @dawidd6 | [ ] | # | [ ] | [ ] |   |   |
| gopkg.in/godo.v2                      |   | @ | [ ] | # | [ ] | [ ] |   | includes executable |
| gopkg.in/godo.v1                      |   | @ | [ ] | # | [ ] | [ ] |   | circular dependencies |
| github.com/mgutz/goa                  |   | @ | [ ] | # | [ ] | [ ] |   | circular dependencies |
| github.com/mgutz/str                  |   | @ | [ ] | # | [ ] | [ ] |   | includes executable / circular dependencies |
| github.com/jesseduffield/lazygit      | lazygit | @jmkim | [x] | [#908894](https://bugs.debian.org/908894) | [x] | [ ] | https://salsa.debian.org/go-team/packages/lazygit | includes executable |


[1] Package name for library is like `golang-github-jesseduffield-gocui-dev` and Salsa repo name is like `golang-github-jesseduffield-gocui`. Both package name and Salsa repo name for executable is like `lazygit`. https://go-team.pages.debian.net/packaging.html#_naming_conventions_2

[2] (wnpp|tracker|packages) : Should be nowhere either https://(wnpp|tracker|packages).debian.org

[3] Submit ITP mail to BTS.