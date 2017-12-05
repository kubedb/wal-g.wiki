```console
$ mkdir -p ~/go/src/github.com/wal-g
$ cd ~/go/src/github.com/wal-g
$ git clone git@github.com:kubedb/wal-g.git
$ cd wal-g/
$ git remote -v
origin	git@github.com:kubedb/wal-g.git (fetch)
origin	git@github.com:kubedb/wal-g.git (push)
$ git remote add upstream https://github.com/wal-g/wal-g.git
$ git pull --rebase upstream master
$ git push origin master

```
