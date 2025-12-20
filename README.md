CVR@DESKTOP-VO6ECHF MINGW64 /d/23b81a05es (master)
$ git config --global user.email chittanuriakshay@gmail.com

CVR@DESKTOP-VO6ECHF MINGW64 /d/23b81a05es (master)
$ git config --global user.name akshaykumar-bot

CVR@DESKTOP-VO6ECHF MINGW64 /d/23b81a05es (master)
$ git init
Reinitialized existing Git repository in D:/23b81a05es/.git/

CVR@DESKTOP-VO6ECHF MINGW64 /d/23b81a05es (master)
$ ls -a
./  ../  .git/  loginpage.css  loginpage.html  ob.js  objects.js  operation.js

CVR@DESKTOP-VO6ECHF MINGW64 /d/23b81a05es (master)
$ ls
loginpage.css  loginpage.html  ob.js  objects.js  operation.js  text1.txt

CVR@DESKTOP-VO6ECHF MINGW64 /d/23b81a05es (master)
$ git add text1.txt

CVR@DESKTOP-VO6ECHF MINGW64 /d/23b81a05es (master)
$ git add .

CVR@DESKTOP-VO6ECHF MINGW64 /d/23b81a05es (master)
$ git status
On branch master
Changes to be committed:
  (use "git restore --staged <file>..." to unstage)
        modified:   loginpage.css
        modified:   loginpage.html
        new file:   ob.js
        new file:   objects.js
        new file:   operation.js
        new file:   text1.txt


CVR@DESKTOP-VO6ECHF MINGW64 /d/23b81a05es (master)
$ git reset
Unstaged changes after reset:
M       loginpage.css
M       loginpage.html

CVR@DESKTOP-VO6ECHF MINGW64 /d/23b81a05es (master)
$ echo "initial line of text">text1.txt

CVR@DESKTOP-VO6ECHF MINGW64 /d/23b81a05es (master)
$ git add text1.txt
warning: in the working copy of 'text1.txt', LF will be replaced by CRLF the nex
t time Git touches it

CVR@DESKTOP-VO6ECHF MINGW64 /d/23b81a05es (master)
$ echo "inital line of text">text2.txt

CVR@DESKTOP-VO6ECHF MINGW64 /d/23b81a05es (master)
$ git add text2.txt
warning: in the working copy of 'text2.txt', LF will be replaced by CRLF the nex
t time Git touches it

CVR@DESKTOP-VO6ECHF MINGW64 /d/23b81a05es (master)
$ git commit -m "commmited"
[master 5711086] commmited
 2 files changed, 2 insertions(+)
 create mode 100644 text1.txt
 create mode 100644 text2.txt

CVR@DESKTOP-VO6ECHF MINGW64 /d/23b81a05es (master)
$ echo "second line">> text1.txt

CVR@DESKTOP-VO6ECHF MINGW64 /d/23b81a05es (master)
$ git status
On branch master
Changes not staged for commit:
  (use "git add <file>..." to update what will be committed)
  (use "git restore <file>..." to discard changes in working directory)
        modified:   loginpage.css
        modified:   loginpage.html
        modified:   text1.txt

Untracked files:
  (use "git add <file>..." to include in what will be committed)
        ob.js
        objects.js
        operation.js

no changes added to commit (use "git add" and/or "git commit -a")

CVR@DESKTOP-VO6ECHF MINGW64 /d/23b81a05es (master)
$ git add text1.txt
warning: in the working copy of 'text1.txt', LF will be replaced by CRLF the nex
t time Git touches it

CVR@DESKTOP-VO6ECHF MINGW64 /d/23b81a05es (master)
$ git status
On branch master
Changes to be committed:
  (use "git restore --staged <file>..." to unstage)
        modified:   text1.txt

Changes not staged for commit:
  (use "git add <file>..." to update what will be committed)
  (use "git restore <file>..." to discard changes in working directory)
        modified:   loginpage.css
        modified:   loginpage.html

Untracked files:
  (use "git add <file>..." to include in what will be committed)
        ob.js
        objects.js
        operation.js


CVR@DESKTOP-VO6ECHF MINGW64 /d/23b81a05es (master)
$ git reset --hard HEAD
HEAD is now at 5711086 commmited

CVR@DESKTOP-VO6ECHF MINGW64 /d/23b81a05es (master)
$ git status
On branch master
Untracked files:
  (use "git add <file>..." to include in what will be committed)
        ob.js
        objects.js
        operation.js

nothing added to commit but untracked files present (use "git add" to track)

CVR@DESKTOP-VO6ECHF MINGW64 /d/23b81a05es (master)
$ git status --list
error: unknown option `list'
usage: git status [<options>] [--] [<pathspec>...]

    -v, --[no-]verbose    be verbose
    -s, --[no-]short      show status concisely
    -b, --[no-]branch     show branch information
    --[no-]show-stash     show stash information
    --[no-]ahead-behind   compute full ahead/behind values
    --[no-]porcelain[=<version>]
                          machine-readable output
    --[no-]long           show status in long format (default)
    -z, --[no-]null       terminate entries with NUL
    -u, --[no-]untracked-files[=<mode>]
                          show untracked files, optional modes: all, normal, no.
 (Default: all)
    --[no-]ignored[=<mode>]
                          show ignored files, optional modes: traditional, match
ing, no. (Default: traditional)
    --[no-]ignore-submodules[=<when>]
                          ignore changes to submodules, optional when: all, dirt
y, untracked. (Default: all)
    --[no-]column[=<style>]
                          list untracked files in columns
    --no-renames          do not detect renames
    --renames             opposite of --no-renames
    -M, --find-renames[=<n>]
                          detect renames, optionally set similarity index


CVR@DESKTOP-VO6ECHF MINGW64 /d/23b81a05es (master)
$ git log
commit 571108635684d1c7a1f1b8e8a35e82bbe269559a (HEAD -> master)
Author: akshaykumar-bot <chittanuriakshay@gmail.com>
Date:   Sat Dec 20 10:01:28 2025 +0530

    commmited

commit 2038ce9bdb3988ae7aecc7153899b98f0cbd5b1c
Author: akshithkumar <gattuprince08@gmail.com>
Date:   Mon Dec 15 10:13:26 2025 +0530

    i added file

CVR@DESKTOP-VO6ECHF MINGW64 /d/23b81a05es (master)
$ git reset --hard HEAD~1
HEAD is now at 2038ce9 i added file

CVR@DESKTOP-VO6ECHF MINGW64 /d/23b81a05es (master)
$ echo "Line-A" >> text3.txt

CVR@DESKTOP-VO6ECHF MINGW64 /d/23b81a05es (master)
$ git add text3.txt
warning: in the working copy of 'text3.txt', LF will be replaced by CRLF the nex
t time Git touches it

CVR@DESKTOP-VO6ECHF MINGW64 /d/23b81a05es (master)
$ git status
On branch master
Changes to be committed:
  (use "git restore --staged <file>..." to unstage)
        new file:   text3.txt

Untracked files:
  (use "git add <file>..." to include in what will be committed)
        ob.js
        objects.js
        operation.js


CVR@DESKTOP-VO6ECHF MINGW64 /d/23b81a05es (master)
$ git commit -m "added lines a and b"
[master d0a5c0c] added lines a and b
 1 file changed, 1 insertion(+)
 create mode 100644 text3.txt

CVR@DESKTOP-VO6ECHF MINGW64 /d/23b81a05es (master)
$ git reset --soft HEAD~1

CVR@DESKTOP-VO6ECHF MINGW64 /d/23b81a05es (master)
$ git status
On branch master
Changes to be committed:
  (use "git restore --staged <file>..." to unstage)
        new file:   text3.txt

Untracked files:
  (use "git add <file>..." to include in what will be committed)
        ob.js
        objects.js
        operation.js


CVR@DESKTOP-VO6ECHF MINGW64 /d/23b81a05es (master)
$ git checkout main
error: pathspec 'main' did not match any file(s) known to git

CVR@DESKTOP-VO6ECHF MINGW64 /d/23b81a05es (master)
$ git checkout master
A       text3.txt
Already on 'master'

CVR@DESKTOP-VO6ECHF MINGW64 /d/23b81a05es (master)
$ git pull
There is no tracking information for the current branch.
Please specify which branch you want to merge with.
See git-pull(1) for details.

    git pull <remote> <branch>

If you wish to set tracking information for this branch you can do so with:

    git branch --set-upstream-to=<remote>/<branch> master


CVR@DESKTOP-VO6ECHF MINGW64 /d/23b81a05es (master)
$ git checkout -b feature-a
Switched to a new branch 'feature-a'

CVR@DESKTOP-VO6ECHF MINGW64 /d/23b81a05es (feature-a)
$ git add .

CVR@DESKTOP-VO6ECHF MINGW64 /d/23b81a05es (feature-a)
$ git commit -m "implement feature a"
[feature-a c73ccd0] implement feature a
 4 files changed, 36 insertions(+)
 create mode 100644 ob.js
 create mode 100644 objects.js
 create mode 100644 operation.js
 create mode 100644 text3.txt

CVR@DESKTOP-VO6ECHF MINGW64 /d/23b81a05es (feature-a)
$ git checkout main
error: pathspec 'main' did not match any file(s) known to git

CVR@DESKTOP-VO6ECHF MINGW64 /d/23b81a05es (feature-a)
$ git checkout master
Switched to branch 'master'

CVR@DESKTOP-VO6ECHF MINGW64 /d/23b81a05es (master)
$ git checkout -b feature-b
Switched to a new branch 'feature-b'

CVR@DESKTOP-VO6ECHF MINGW64 /d/23b81a05es (feature-b)
$ git add text1.txt

CVR@DESKTOP-VO6ECHF MINGW64 /d/23b81a05es (feature-b)
$ git commit -m "implement"
[feature-b 10318a4] implement
 1 file changed, 1 insertion(+)
 create mode 100644 text1.txt

CVR@DESKTOP-VO6ECHF MINGW64 /d/23b81a05es (feature-b)
$ git checkout master
Switched to branch 'master'

CVR@DESKTOP-VO6ECHF MINGW64 /d/23b81a05es (master)
$ git checkout -b feature-c
Switched to a new branch 'feature-c'

CVR@DESKTOP-VO6ECHF MINGW64 /d/23b81a05es (feature-c)
$ git add text1.txt

CVR@DESKTOP-VO6ECHF MINGW64 /d/23b81a05es (feature-c)
$ git commit -m "changes"
[feature-c 269af2b] changes
 1 file changed, 1 insertion(+)
 create mode 100644 text1.txt

CVR@DESKTOP-VO6ECHF MINGW64 /d/23b81a05es (feature-c)
$ git checkout master
Switched to branch 'master'

CVR@DESKTOP-VO6ECHF MINGW64 /d/23b81a05es (master)
$ git branch\
>
  feature-a
  feature-b
  feature-c
* master

CVR@DESKTOP-VO6ECHF MINGW64 /d/23b81a05es (master)
$ git checkout feature-b
Switched to branch 'feature-b'

CVR@DESKTOP-VO6ECHF MINGW64 /d/23b81a05es (feature-b)
$ git add text2.txt

CVR@DESKTOP-VO6ECHF MINGW64 /d/23b81a05es (feature-b)
$ git commit "changed files"
error: pathspec 'changed files' did not match any file(s) known to git

CVR@DESKTOP-VO6ECHF MINGW64 /d/23b81a05es (feature-b)
$ git commit -m "changed files"
[feature-b 23e4eeb] changed files
 1 file changed, 1 insertion(+)
 create mode 100644 text2.txt

CVR@DESKTOP-VO6ECHF MINGW64 /d/23b81a05es (feature-b)
$ git checkout master
Switched to branch 'master'

CVR@DESKTOP-VO6ECHF MINGW64 /d/23b81a05es (master)
$ git push -u origin feature-b
fatal: 'origin' does not appear to be a git repository
fatal: Could not read from remote repository.

Please make sure you have the correct access rights
and the repository exists.

CVR@DESKTOP-VO6ECHF MINGW64 /d/23b81a05es (master)
$ git push origin feature-b
fatal: 'origin' does not appear to be a git repository
fatal: Could not read from remote repository.

Please make sure you have the correct access rights
and the repository exists.

CVR@DESKTOP-VO6ECHF MINGW64 /d/23b81a05es (master)
$ git remote -v

CVR@DESKTOP-VO6ECHF MINGW64 /d/23b81a05es (master)
$ git remote add origin https://github.com/akshaykumar-bot/cvr.git

CVR@DESKTOP-VO6ECHF MINGW64 /d/23b81a05es (master)
$ git push origin feature-b
info: please complete authentication in your browser...
Enumerating objects: 9, done.
Counting objects: 100% (9/9), done.
Delta compression using up to 16 threads
Compressing objects: 100% (6/6), done.
Writing objects: 100% (9/9), 677 bytes | 677.00 KiB/s, done.
Total 9 (delta 2), reused 0 (delta 0), pack-reused 0 (from 0)
remote: Resolving deltas: 100% (2/2), done.
remote:
remote: Create a pull request for 'feature-b' on GitHub by visiting:
remote:      https://github.com/akshaykumar-bot/cvr/pull/new/feature-b
remote:
To https://github.com/akshaykumar-bot/cvr.git
 * [new branch]      feature-b -> feature-b

CVR@DESKTOP-VO6ECHF MINGW64 /d/23b81a05es (master)
$ git push -u origin feature-c
Enumerating objects: 4, done.
Counting objects: 100% (4/4), done.
Delta compression using up to 16 threads
Compressing objects: 100% (2/2), done.
Writing objects: 100% (3/3), 301 bytes | 301.00 KiB/s, done.
Total 3 (delta 0), reused 0 (delta 0), pack-reused 0 (from 0)
remote:
remote: Create a pull request for 'feature-c' on GitHub by visiting:
remote:      https://github.com/akshaykumar-bot/cvr/pull/new/feature-c
remote:
To https://github.com/akshaykumar-bot/cvr.git
 * [new branch]      feature-c -> feature-c
branch 'feature-c' set up to track 'origin/feature-c'.

CVR@DESKTOP-VO6ECHF MINGW64 /d/23b81a05es (master)
$ git push -u origin feature-a
Enumerating objects: 6, done.
Counting objects: 100% (6/6), done.
Delta compression using up to 16 threads
Compressing objects: 100% (4/4), done.
Writing objects: 100% (5/5), 656 bytes | 656.00 KiB/s, done.
Total 5 (delta 0), reused 0 (delta 0), pack-reused 0 (from 0)
remote:
remote: Create a pull request for 'feature-a' on GitHub by visiting:
remote:      https://github.com/akshaykumar-bot/cvr/pull/new/feature-a
remote:
To https://github.com/akshaykumar-bot/cvr.git
 * [new branch]      feature-a -> feature-a
branch 'feature-a' set up to track 'origin/feature-a'.

CVR@DESKTOP-VO6ECHF MINGW64 /d/23b81a05es (master)
$ git checkout feature-a
Switched to branch 'feature-a'
Your branch is up to date with 'origin/feature-a'.

CVR@DESKTOP-VO6ECHF MINGW64 /d/23b81a05es (feature-a)
$ git pull origin feature-b
From https://github.com/akshaykumar-bot/cvr
 * branch            feature-b  -> FETCH_HEAD
hint: Waiting for your editor to close the file... error: cannot spawn code_wait
: No such file or directory
error: unable to start editor 'code_wait'
Not committing merge; use 'git commit' to complete the merge.

CVR@DESKTOP-VO6ECHF MINGW64 /d/23b81a05es (feature-a|MERGING)
$ git merge feature-a
fatal: You have not concluded your merge (MERGE_HEAD exists).
Please, commit your changes before you merge.

CVR@DESKTOP-VO6ECHF MINGW64 /d/23b81a05es (feature-a|MERGING)
$ git pull origin feature-a
error: You have not concluded your merge (MERGE_HEAD exists).
hint: Please, commit your changes before merging.
fatal: Exiting because of unfinished merge.

CVR@DESKTOP-VO6ECHF MINGW64 /d/23b81a05es (feature-a|MERGING)
$ git merge feature-b
fatal: You have not concluded your merge (MERGE_HEAD exists).
Please, commit your changes before you merge.

CVR@DESKTOP-VO6ECHF MINGW64 /d/23b81a05es (feature-a|MERGING)
$ git commit "changed"
fatal: cannot do a partial commit during a merge.

CVR@DESKTOP-VO6ECHF MINGW64 /d/23b81a05es (feature-a|MERGING)
$ git commit
hint: Waiting for your editor to close the file... error: cannot spawn code_wait
: No such file or directory
error: unable to start editor 'code_wait'
Please supply the message using either -m or -F option.

CVR@DESKTOP-VO6ECHF MINGW64 /d/23b81a05es (feature-a|MERGING)
$ git commit
hint: Waiting for your editor to close the file... error: cannot spawn code_wait
: No such file or directory
error: unable to start editor 'code_wait'
Please supply the message using either -m or -F option.

CVR@DESKTOP-VO6ECHF MINGW64 /d/23b81a05es (feature-a|MERGING)
$ ^C

CVR@DESKTOP-VO6ECHF MINGW64 /d/23b81a05es (feature-a|MERGING)
$ git status
On branch feature-a
Your branch is up to date with 'origin/feature-a'.

All conflicts fixed but you are still merging.
  (use "git commit" to conclude merge)

Changes to be committed:
        new file:   text1.txt
        new file:   text2.txt


CVR@DESKTOP-VO6ECHF MINGW64 /d/23b81a05es (feature-a|MERGING)
$ git commit
hint: Waiting for your editor to close the file... error: cannot spawn code_wait
: No such file or directory
error: unable to start editor 'code_wait'
Please supply the message using either -m or -F option.

CVR@DESKTOP-VO6ECHF MINGW64 /d/23b81a05es (feature-a|MERGING)
$ git commit -m "sucees"
[feature-a e38587f] sucees

CVR@DESKTOP-VO6ECHF MINGW64 /d/23b81a05es (feature-a)
$ git checkout main
error: pathspec 'main' did not match any file(s) known to git

CVR@DESKTOP-VO6ECHF MINGW64 /d/23b81a05es (feature-a)
$ git checkout master
Switched to branch 'master'

CVR@DESKTOP-VO6ECHF MINGW64 /d/23b81a05es (master)
$ git merge feature-a feature-b feature-c
Fast-forwarding to: feature-a
Trying simple merge with feature-c
Simple merge did not work, trying automatic merge.
Added text1.txt in both, but differently.
ERROR: content conflict in text1.txt
fatal: merge program failed
Automatic merge failed; fix conflicts and then commit the result.

CVR@DESKTOP-VO6ECHF MINGW64 /d/23b81a05es (master|MERGING)
$ git status
On branch master
You have unmerged paths.
  (fix conflicts and run "git commit")
  (use "git merge --abort" to abort the merge)

Changes to be committed:
        new file:   ob.js
        new file:   objects.js
        new file:   operation.js
        new file:   text2.txt
        new file:   text3.txt

Unmerged paths:
  (use "git add <file>..." to mark resolution)
        both added:      text1.txt


CVR@DESKTOP-VO6ECHF MINGW64 /d/23b81a05es (master|MERGING)
$ git add text1.txt
warning: in the working copy of 'text1.txt', LF will be replaced by CRLF the nex
t time Git touches it

CVR@DESKTOP-VO6ECHF MINGW64 /d/23b81a05es (master|MERGING)
$ git commit -m "resolve the megre conflict"
[master e2da056] resolve the megre conflict

CVR@DESKTOP-VO6ECHF MINGW64 /d/23b81a05es (master)
$ git merge feature-a feature-b feature-c
Already up to date.

CVR@DESKTOP-VO6ECHF MINGW64 /d/23b81a05es (master)
$ git clone
fatal: You must specify a repository to clone.

usage: git clone [<options>] [--] <repo> [<dir>]

    -v, --[no-]verbose    be more verbose
    -q, --[no-]quiet      be more quiet
    --[no-]progress       force progress reporting
    --[no-]reject-shallow don't clone shallow repository
    -n, --no-checkout     don't create a checkout
    --checkout            opposite of --no-checkout
    --[no-]bare           create a bare repository
    --[no-]mirror         create a mirror repository (implies --bare)
    -l, --[no-]local      to clone from a local repository
    --no-hardlinks        don't use local hardlinks, always copy
    --hardlinks           opposite of --no-hardlinks
    -s, --[no-]shared     setup as shared repository
    --[no-]recurse-submodules[=<pathspec>]
                          initialize submodules in the clone
    --[no-]recursive ...  alias of --recurse-submodules
    -j, --[no-]jobs <n>   number of submodules cloned in parallel
    --[no-]template <template-directory>
                          directory from which templates will be used
    --[no-]reference <repo>
                          reference repository
    --[no-]reference-if-able <repo>
                          reference repository
    --[no-]dissociate     use --reference only while cloning
    -o, --[no-]origin <name>
                          use <name> instead of 'origin' to track upstream
    -b, --[no-]branch <branch>
                          checkout <branch> instead of the remote's HEAD
    --[no-]revision <rev> clone single revision <rev> and check out
    -u, --[no-]upload-pack <path>
                          path to git-upload-pack on the remote
    --[no-]depth <depth>  create a shallow clone of that depth
    --[no-]shallow-since <time>
                          create a shallow clone since a specific time
    --[no-]shallow-exclude <ref>
                          deepen history of shallow clone, excluding ref
    --[no-]single-branch  clone only one branch, HEAD or --branch
    --[no-]tags           clone tags, and make later fetches not to follow them
    --[no-]shallow-submodules
                          any cloned submodules will be shallow
    --[no-]separate-git-dir <gitdir>
                          separate git dir from working tree
    --[no-]ref-format <format>
                          specify the reference format to use
    -c, --[no-]config <key=value>
                          set config inside the new repository
    --[no-]server-option <server-specific>
                          option to transmit
    -4, --ipv4            use IPv4 addresses only
    -6, --ipv6            use IPv6 addresses only
    --[no-]filter <args>  object filtering
    --[no-]also-filter-submodules
                          apply partial clone filters to submodules
    --[no-]remote-submodules
                          any cloned submodules will use their remote-tracking b
ranch
    --[no-]sparse         initialize sparse-checkout file to include only files
at root
    --[no-]bundle-uri <uri>
                          a URI for downloading bundles before fetching from ori
gin remote


CVR@DESKTOP-VO6ECHF MINGW64 /d/23b81a05es (master)
$ git clone https://github.com/akshaykumar-bot/cvr.git
Cloning into 'cvr'...
remote: Enumerating objects: 20, done.
remote: Counting objects: 100% (20/20), done.
remote: Compressing objects: 100% (12/12), done.
remote: Total 20 (delta 5), reused 17 (delta 2), pack-reused 0 (from 0)
Receiving objects: 100% (20/20), 30.36 KiB | 7.59 MiB/s, done.
Resolving deltas: 100% (5/5), done.

CVR@DESKTOP-VO6ECHF MINGW64 /d/23b81a05es (master)
$
