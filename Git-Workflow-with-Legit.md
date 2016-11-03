## Legit

[Legit](http://www.git-legit.org) is a lightweight python wrapper around git. See the website for some of what legit provides.

## Legit Workflow

Below I perform the following steps at the command line:

0. Start from the repo's master branch

        (buzzfizz) ✔ ~/Source/buzzfizz [master|✔]
        15:34 $ git pull
        Already up-to-date.
        (buzzfizz) ✔ ~/Source/buzzfizz [master|✔]
        15:34 $ git status
        On branch master
        Your branch is up-to-date with 'origin/master'.
        nothing to commit, working tree clean
0. Create a feature branch using the pattern issue#_short_description_of_feature

        (buzzfizz) ✔ ~/Source/buzzfizz [master|✔]
        15:34 $ git sprout 3_working_with_legit
        Branching master to 3_working_with_legit.
        (buzzfizz) ✔ ~/Source/buzzfizz [3_working_with_legit L|✔]
0. Make the desired feature change

        15:35 $ vi README.md
        (buzzfizz) ✔ ~/Source/buzzfizz [3_working_with_legit L|✚ 1]

0. Diff the repo

        15:59 $ git diff
        diff --git a/README.md b/README.md
        index 8aadfb4..4405405 100644
        --- a/README.md
        +++ b/README.md
        @@ -1 +1,3 @@
         # BuzzFizz
        +
        +## Working with GitHub!

0. Stage the file to be committed to the feature branch

        (buzzfizz) ✔ ~/Source/buzzfizz [3_working_with_legit L|✚ 1]
        15:59 $ git add README.md

0. Commit the file

        (buzzfizz) ✔ ~/Source/buzzfizz [3_working_with_legit L|●1]
        15:59 $ git commit -m 'Add comment'
        [3_working_with_legit 9badea6] Add comment
        1 file changed, 2 insertions(+)

0. Push the feature branch to github (the remote origin)

        (buzzfizz) ✔ ~/Source/buzzfizz [3_working_with_legit L|✔]
        15:59 $ git push
        fatal: The current branch 3_working_with_legit has no upstream branch.
        To push the current branch and set the remote as upstream, use

            git push --set-upstream origin 3_working_with_legit

        (buzzfizz) ✘-128 ~/Source/buzzfizz [3_working_with_legit L|✔]
        15:59 $     git push --set-upstream origin 3_working_with_legit
        Counting objects: 3, done.
        Delta compression using up to 4 threads.
        Compressing objects: 100% (2/2), done.
        Writing objects: 100% (3/3), 288 bytes | 0 bytes/s, done.
        Total 3 (delta 1), reused 0 (delta 0)
        remote: Resolving deltas: 100% (1/1), completed with 1 local objects.
        To github.com:davidthewatson/buzzfizz.git
         * [new branch]      3_working_with_legit -> 3_working_with_legit
        Branch 3_working_with_legit set up to track remote branch 3_working_with_legit from origin.

![Open a pull request](https://goo.gl/photos/6Nfd89oGasXt42Qb9)