```
git push origin --delete lulu (delete remote branch)
git push origin HEAD:superuser-role
git branch --set-upstream-to=remotes/origin/superuser-role
git submodule update --init --recursive
```

- How to remove certain commits from a PR?
```
git checkout feature/DCMP-959
git merge origin/master
# keep all the files as they are in working dir, but remove all commits
git reset --soft origin/master
git commit -m 'Nice looking message'
# will re-write the commits in your remote branch
git push -f origin HEAD:refs/heads/feature/DCMP-959

git rebase -i 3eab95ec837770d18b97f9db4b56e410c7ee3c04
```

- 在每次提完PR之后，checkout到源分支上reset head，再push -f
```
git checkout origin/2.0   //源分支
git log                   //查看最初的head
git reset commitId --hard //强制reset
git push -f               //强制提交

git fetch 
git merge basic
```

```
ssh -vT git@github.ibm.com (check detail log)
ssh-add ~/.ssh/lulu_git_rsa (add different id , if not id_rsa default one)
```