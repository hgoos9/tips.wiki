# git migration

https://gist.github.com/dbirks/ed249df1912ec11214327a06e24d816c


```

git clone --mirror git@bitbucket.org:orgname/$REPO.git
cd $REPO.git
git remote set-url origin git@github.com:orgname/$REPO.git
git push --mirror

```