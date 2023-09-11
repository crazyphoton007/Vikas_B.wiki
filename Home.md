ubuntu@run-64ff26c2426945166974f304-ksww7:/mnt/CFP_4.6.X$ git push origin main
error: src refspec main does not match any.
error: failed to push some refs to 'https://github.com/bayer-int/CFP_4.6.X.git'
ubuntu@run-64ff26c2426945166974f304-ksww7:/mnt/CFP_4.6.X$ git push origin master
Username for 'https://github.com': bayer-int
Password for 'https://bayer-int@github.com':
Counting objects: 17, done.
Delta compression using up to 8 threads.
Compressing objects: 100% (11/11), done.
Writing objects: 100% (17/17), 1.47 KiB | 1.47 MiB/s, done.
Total 17 (delta 3), reused 0 (delta 0)
remote: Resolving deltas: 100% (3/3), done.
remote:
remote: Create a pull request for 'master' on GitHub by visiting:
remote:      https://github.com/bayer-int/CFP_4.6.X/pull/new/master
remote:
To https://github.com/bayer-int/CFP_4.6.X.git
 * [new branch]      master -> master
ubuntu@run-64ff26c2426945166974f304-ksww7:/mnt/CFP_4.6.X$ git branch
* master
ubuntu@run-64ff26c2426945166974f304-ksww7:/mnt/CFP_4.6.X$ git checkout main
error: pathspec 'main' did not match any file(s) known to git.
ubuntu@run-64ff26c2426945166974f304-ksww7:/mnt/CFP_4.6.X$ git status
On branch master
nothing to commit, working tree clean
ubuntu@run-64ff26c2426945166974f304-ksww7:/mnt/CFP_4.6.X$ git checkout master
Already on 'master'
ubuntu@run-64ff26c2426945166974f304-ksww7:/mnt/CFP_4.6.X$ git branch -m master main
ubuntu@run-64ff26c2426945166974f304-ksww7:/mnt/CFP_4.6.X$ git push -u origin main
Username for 'https://github.com': bayer-int
Password for 'https://bayer-int@github.com':
To https://github.com/bayer-int/CFP_4.6.X.git
 ! [rejected]        main -> main (fetch first)
error: failed to push some refs to 'https://github.com/bayer-int/CFP_4.6.X.git'
hint: Updates were rejected because the remote contains work that you do
hint: not have locally. This is usually caused by another repository pushing
hint: to the same ref. You may want to first integrate the remote changes
hint: (e.g., 'git pull ...') before pushing again.
hint: See the 'Note about fast-forwards' in 'git push --help' for details.