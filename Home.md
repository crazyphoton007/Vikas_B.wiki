Run Rscript .github/scripts/deploy.R
Deployment succeeded.
{html_document}
<html dir="ltr" class="" lang="en">
[1] <head>\n<title>Sign in to your account</title>\n<meta http-equiv="Content ...
[2] <body data-bind="defineGlobals: ServerData, bodyCssClass" class="cb" styl ...
0s
Post job cleanup.
/usr/bin/git version
git version [2](https://github.com/bayer-int/CFP_4.6.X/actions/runs/6168607254/job/16741389386#step:12:2).42.0
Temporarily overriding HOME='/home/runner/work/_temp/[3](https://github.com/bayer-int/CFP_4.6.X/actions/runs/6168607254/job/16741389386#step:12:3)2b9[4](https://github.com/bayer-int/CFP_4.6.X/actions/runs/6168607254/job/16741389386#step:12:4)ac7-b8df-4b73-908c-faf938849b7c' before making global git config changes
Adding repository directory to the temporary git global config as a safe directory
/usr/bin/git config --global --add safe.directory /home/runner/work/CFP_4.[6](https://github.com/bayer-int/CFP_4.6.X/actions/runs/6168607254/job/16741389386#step:12:6).X/CFP_4.6.X
/usr/bin/git config --local --name-only --get-regexp core\.sshCommand
/usr/bin/git submodule foreach --recursive sh -c "git config --local --name-only --get-regexp 'core\.sshCommand' && git config --local --unset-all 'core.sshCommand' || :"
/usr/bin/git config --local --name-only --get-regexp http\.https\:\/\/github\.com\/\.extraheader
http.https://github.com/.extraheader
/usr/bin/git config --local --unset-all http.https://github.com/.extraheader
/usr/bin/git submodule foreach --recursive sh -c "git config --local --name-only --get-regexp 'http\.https\:\/\/github\.com\/\.extraheader' && git config --local --unset-all 'http.https://github.com/.extraheader' || :"