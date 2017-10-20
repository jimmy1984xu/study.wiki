
## 同步上游
一般上游的仓库会fork到自己的远端，然后再从自己的远端clone到本地。
  upstream  --fork-->  origin  --clone-->  local

默认clone到local之后，只有origin，通过git remote add命令添加上游仓库的地址
```
#git remote -v
origin  git@xxx.git (fetch)
origin  git@xxx.git (push)
#git remote add upstream git@yyy.git
#git remote -v
origin  git@xxx.git (fetch)
origin  git@xxx.git (push)
upstream        git@yyy.git (fetch)
upstream        git@yyy.git (push)
```

接下来，保持本地仓库和上游仓库同步，以及更新到origin仓库。
```
git fetch upstream
git checkout master
git merge upstream/master
git push origin master
```