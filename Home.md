Welcome to the Hello-World wiki!

# GitHub:  From New to Push

## Plan A

1. new repository
2. `git clone`
3. do what you want in the cloned directory
4. `git add . `(update cache)
5. `git rm -r --cached . `(clear cache)
6. `git commit -m "say something"`
7. `git push .`
8. well done

## Plan B

1. new repository
2. enter the project which you want to push
3. initial git: `git init`
4. add all files to git cache: `git add .`
5. commit to git: `git commit -m "your comment"`
6. link remote (new)repository  on GitHub: `git remote add origin https://github.com/jackiekoon/repository-name.git`
7. fatal if remote origin exists. do this before repeating step 6: `git remote rm origin`
8. `git push -u origin master`
9. well done

