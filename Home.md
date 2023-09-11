ubuntu@run-64ff26c2426945166974f304-ksww7:/mnt/CFP_4.6.X$ git pull origin main
Username for 'https://github.com': bayer-int
Password for 'https://bayer-int@github.com':
remote: Enumerating objects: 34, done.
remote: Counting objects: 100% (34/34), done.
remote: Compressing objects: 100% (22/22), done.
remote: Total 34 (delta 4), reused 30 (delta 4), pack-reused 0
Unpacking objects: 100% (34/34), done.
From https://github.com/bayer-int/CFP_4.6.X
 * branch            main       -> FETCH_HEAD
 * [new branch]      main       -> origin/main
fatal: refusing to merge unrelated histories
ubuntu@run-64ff26c2426945166974f304-ksww7:/mnt/CFP_4.6.X$ git commit -am "Merged remote main into local main"
On branch main
nothing to commit, working tree clean
ubuntu@run-64ff26c2426945166974f304-ksww7:/mnt/CFP_4.6.X$ git push -u origin main
Username for 'https://github.com': bayer-int
Password for 'https://bayer-int@github.com':
To https://github.com/bayer-int/CFP_4.6.X.git
 ! [rejected]        main -> main (non-fast-forward)
error: failed to push some refs to 'https://github.com/bayer-int/CFP_4.6.X.git'
hint: Updates were rejected because the tip of your current branch is behind
hint: its remote counterpart. Integrate the remote changes (e.g.
hint: 'git pull ...') before pushing again.
hint: See the 'Note about fast-forwards' in 'git push --help' for details.