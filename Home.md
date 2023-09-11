ubuntu@run-64ff26c2426945166974f304-ksww7:/mnt/CFP_4.6.X$ git add .
ubuntu@run-64ff26c2426945166974f304-ksww7:/mnt/CFP_4.6.X$ git status
On branch master
Changes to be committed:
  (use "git reset HEAD <file>..." to unstage)

        new file:   .gitignore
        new file:   CFP_4.6.X.Rproj
        new file:   domino.Rhistory
        new file:   git_setup.sh

ubuntu@run-64ff26c2426945166974f304-ksww7:/mnt/CFP_4.6.X$ git commit -m "tt"
[master 3d750e0] tt
 4 files changed, 19 insertions(+)
 create mode 100644 .gitignore
 create mode 100644 CFP_4.6.X.Rproj
 create mode 100644 domino.Rhistory
 create mode 100755 git_setup.sh
ubuntu@run-64ff26c2426945166974f304-ksww7:/mnt/CFP_4.6.X$ git push origin main
error: src refspec main does not match any.
error: failed to push some refs to 'origin'