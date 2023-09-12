0s
Run Rscript .github/scripts/deploy.R
Loading required package: httr
Deployment succeeded.
0s
Post job cleanup.
/usr/bin/git version
git version [2](https://github.com/bayer-int/CFP_4.6.X/actions/runs/6162130451/job/16722930142#step:14:2).42.0
Temporarily overriding HOME='/home/runner/work/_temp/d6f9[3](https://github.com/bayer-int/CFP_4.6.X/actions/runs/6162130451/job/16722930142#step:14:3)fe8-7deb-[4](https://github.com/bayer-int/CFP_4.6.X/actions/runs/6162130451/job/16722930142#step:14:4)09d-9fec-4[5](https://github.com/bayer-int/CFP_4.6.X/actions/runs/6162130451/job/16722930142#step:14:5)ddb9de7dc0' before making global git config changes
Adding repository directory to the temporary git global config as a safe directory
/usr/bin/git config --global --add safe.directory /home/runner/work/CFP_4.[6](https://github.com/bayer-int/CFP_4.6.X/actions/runs/6162130451/job/16722930142#step:14:6).X/CFP_4.6.X
/usr/bin/git config --local --name-only --get-regexp core\.sshCommand
/usr/bin/git submodule foreach --recursive sh -c "git config --local --name-only --get-regexp 'core\.sshCommand' && git config --local --unset-all 'core.sshCommand' || :"
/usr/bin/git config --local --name-only --get-regexp http\.https\:\/\/github\.com\/\.extraheader
http.https://github.com/.extraheader
/usr/bin/git config --local --unset-all http.https://github.com/.extraheader
/usr/bin/git submodule foreach --recursive sh -c "git config --local --name-only --get-regexp 'http\.https\:\/\/github\.com\/\.extraheader' && git config --local --unset-all 'http.https://github.com/.extraheader' || :"
0s
Cleaning up orphan processes