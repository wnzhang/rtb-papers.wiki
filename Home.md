# Syncing with upstreams

## Run  git remote -v      
If already setup it will show
```shell
upstream	https://github.com/wnzhang/rtb-papers.git (fetch)
upstream	https://github.com/wnzhang/rtb-papers.git (push)
```

## If not already setup run
```shell
git remote add upstream https://github.com/wnzhang/rtb-papers.git  
```

## Updating with remote
```shell
git fetch upstream
git checkout master
git merge upstream/master
```
## Push changes to github