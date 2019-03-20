# Dependency graph

## Dependency graph
![lazygit-dependencies](https://github.com/jesseduffield/lazygit-debian/raw/master/deps-graph/exported/20190311.png)
https://github.com/jesseduffield/lazygit-debian/raw/master/deps-graph/exported/20190311.png

## Packaging step
- First, finish all the leaf dependencies. (tgz, go-billy.v4, ...)
- When the leaf (or leaves) uploaded to main, start package its parent. (go-git.v4, minimist, ...)
- Recursion.
- NOTE: Until 12/4 (buster release date; [during freeze](https://release.debian.org/buster/freeze_policy.html)), no packages will be uploaded to main.