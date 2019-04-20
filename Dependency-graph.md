# Dependency graph

## Dependency graph
![lazygit-dependencies](https://raw.githubusercontent.com/jesseduffield/lazygit-debian/master/deps-graph/exported/20190421.png)
https://raw.githubusercontent.com/jesseduffield/lazygit-debian/master/deps-graph/exported/20190421.png

## Packaging step
- First, finish all the leaf dependencies. (tgz, go-billy.v4, ...)
- When the leaf (or leaves) uploaded to main, start package its parent. (ssh, go-git-fixtures.v3, ...)
- Recursion.
- NOTE: Until 12/4 (buster release date; [during freeze](https://release.debian.org/buster/freeze_policy.html)), no packages will be uploaded to main.