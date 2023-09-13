Run Rscript .github/scripts/deploy.R
Loading required package: httr
{html_document}
<html dir="ltr" class="" lang="en">
[1] <head>\n<title>Sign in to your account</title>\n<meta http-equiv="Content ...
[2] <body data-bind="defineGlobals: ServerData, bodyCssClass" class="cb" styl ...
0s
Post job cleanup.
/usr/bin/git version
git version 2.42.0
Temporarily overriding HOME='/home/runner/work/_temp/b213b265-2a20-4f35-a780-c[18](https://github.com/bayer-int/CFP_4.6.X/actions/runs/6164593590/job/16730619881#step:7:19)c565c[1](https://github.com/bayer-int/CFP_4.6.X/actions/runs/6164593590/job/16730619881#step:14:1)f6a' before making global git config changes
Adding repository directory to the temporary git global config as a safe directory
/usr/bin/git config --global --add safe.directory /home/runner/work/CFP_[4](https://github.com/bayer-int/CFP_4.6.X/actions/runs/6164593590/job/16730619881#step:14:4).[6](https://github.com/bayer-int/CFP_4.6.X/actions/runs/6164593590/job/16730619881#step:14:6).X/CFP_4.6.X
/usr/bin/git config --local --name-only --get-regexp core\.sshCommand
/usr/bin/git submodule foreach --recursive sh -c "git config --local --name-only --get-regexp 'core\.sshCommand' && git config --local --unset-all 'core.sshCommand' || :"
/usr/bin/git config --local --name-only --get-regexp http\.https\:\/\/github\.com\/\.extraheader
http.https://github.com/.extraheader
/usr/bin/git config --local --unset-all http.https://github.com/.extraheader
/usr/bin/git submodule foreach --recursive sh -c "git config --local --name-only --get-regexp 'http\.https\:\/\/github\.com\/\.extraheader' && git config --local --unset-all 'http.https://github.com/.extraheader' || :"