# Dependency graph

## Dependency graph
![lazygit-dependencies](https://raw.githubusercontent.com/jesseduffield/lazygit-debian/master/deps-graph/exported/20230905.png)
https://raw.githubusercontent.com/jesseduffield/lazygit-debian/master/deps-graph/exported/20230905.png

## Packaging step
- First, finish all the leaf dependencies. (tgz, go-billy.v4, ...)
- When the leaf (or leaves) uploaded to main, start package its parent. (ssh, go-git-fixtures.v3, ...)
- Recursion.