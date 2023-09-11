ubuntu@run-64ff26c2426945166974f304-ksww7:/mnt/CFP_4.6.X$ git add tes.R
ubuntu@run-64ff26c2426945166974f304-ksww7:/mnt/CFP_4.6.X$ git status
On branch master
Changes to be committed:
  (use "git reset HEAD <file>..." to unstage)

        new file:   git_setup.sh
        new file:   tes.R

ubuntu@run-64ff26c2426945166974f304-ksww7:/mnt/CFP_4.6.X$
ubuntu@run-64ff26c2426945166974f304-ksww7:/mnt/CFP_4.6.X$ git commit -m "initial"
[master cd40243] initial
 2 files changed, 3 insertions(+)
 create mode 100644 git_setup.sh
 create mode 100644 tes.R
ubuntu@run-64ff26c2426945166974f304-ksww7:/mnt/CFP_4.6.X$ git push origin main
error: src refspec main does not match any.
error: failed to push some refs to 'origin'
ubuntu@run-64ff26c2426945166974f304-ksww7:/mnt/CFP_4.6.X$ git push origin master
fatal: 'origin' does not appear to be a git repository
fatal: Could not read from remote repository.

Please make sure you have the correct access rights
and the repository exists.