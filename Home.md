Run Rscript .github/scripts/deploy.R
Loading required package: httr
Deployment succeeded.
{html_document}
<html dir="ltr" class="" lang="en">
[1] <head>\n<title>Sign in to your account</title>\n<meta http-equiv="Content ...
[2] <body data-bind="defineGlobals: ServerData, bodyCssClass" class="cb" styl ...
0s
Post job cleanup.
/usr/bin/git version
git version 2.42.0
Temporarily overriding HOME='/home/runner/work/_temp/52927181-1bb2-48f4-844c-d02[13](https://github.com/bayer-int/CFP_4.6.X/actions/runs/6162430052/job/16723880838#step:7:14)a6[1](https://github.com/bayer-int/CFP_4.6.X/actions/runs/6162430052/job/16723880838#step:14:1)fad[3](https://github.com/bayer-int/CFP_4.6.X/actions/runs/6162430052/job/16723880838#step:14:3)' before making global git config changes
Adding repository directory to the temporary git global config as a safe directory
/usr/bin/git config --global --add safe.directory /home/runner/work/CFP_[4](https://github.com/bayer-int/CFP_4.6.X/actions/runs/6162430052/job/16723880838#step:14:4).[6](https://github.com/bayer-int/CFP_4.6.X/actions/runs/6162430052/job/16723880838#step:14:6).X/CFP_4.6.X
/usr/bin/git config --local --name-only --get-regexp core\.sshCommand
/usr/bin/git submodule foreach --recursive sh -c "git config --local --name-only --get-regexp 'core\.sshCommand' && git config --local --unset-all 'core.sshCommand' || :"
/usr/bin/git config --local --name-only --get-regexp http\.https\:\/\/github\.com\/\.extraheader
http.https://github.com/.extraheader
/usr/bin/git config --local --unset-all http.https://github.com/.extraheader
/usr/bin/git submodule foreach --recursive sh -c "git config --local --name-only --get-regexp 'http\.https\:\/\/github\.com\/\.extraheader' && git config --local --unset-all 'http.https://github.com/.extraheader' || :"