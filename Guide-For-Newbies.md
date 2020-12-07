This is guidelines for newbies to make familiar with Dienthoaigiakho.vn !

Guide dev on Git:

1. checkout branch dev: `git checkout dev`
2. checkout new branch: `git checkout -b "<user_name>/<branch_name>`. Exp: `git checkout phong/create-new-template`
3. dev on branch just created
4. Git flow to push code: 
* `git add <file>`
* `git commit -m "<message>"`
* `git fetch origin`
* `git rebase origin/dev`
* `git push origin <branch_name>`.  Exp: `git push origin phong/create-new-template`

5. Create pull request: destination is branch `dev` 
6. Add comments: ref to issue number, exp: "ref #111 contents: blah blah blah"
7. Assign to leader/manager, add reviewer (leader/manager) and then Submit.