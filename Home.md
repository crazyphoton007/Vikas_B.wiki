Run Rscript .github/scripts/deploy.R
Deployment URL: ***deploy 
Request Details:
$app_dir
[1] "."

$app_name
[1] "CFP_X_test"

$email
[1] "vikasdeep.shukla.ext@bayer.com"

Deployment succeeded.
{html_document}
<html dir="ltr" class="" lang="en">
[1] <head>\n<title>Sign in to your account</title>\n<meta http-equiv="Content ...
[2] <body data-bind="defineGlobals: ServerData, bodyCssClass" class="cb" styl ...
0s
Post job cleanup.
/usr/bin/git version
git version 2.42.0
Temporarily overriding HOME='/home/runner/work/_temp/a531a65e-8[28](https://github.com/bayer-int/CFP_4.6.X/actions/runs/6169004869/job/16742458785#step:6:29)2-4f[1](https://github.com/bayer-int/CFP_4.6.X/actions/runs/6169004869/job/16742458785#step:12:1)4-ac1[2](https://github.com/bayer-int/CFP_4.6.X/actions/runs/6169004869/job/16742458785#step:12:2)-02eb[4](https://github.com/bayer-int/CFP_4.6.X/actions/runs/6169004869/job/16742458785#step:12:4)8f[5](https://github.com/bayer-int/CFP_4.6.X/actions/runs/6169004869/job/16742458785#step:12:5)2d5e' before making global git config changes
Adding repository directory to the temporary git global config as a safe directory
/usr/bin/git config --global --add safe.directory /home/runner/work/CFP_4.[6](https://github.com/bayer-int/CFP_4.6.X/actions/runs/6169004869/job/16742458785#step:12:6).X/CFP_4.6.X
/usr/bin/git config --local --name-only --get-regexp core\.sshCommand
/usr/bin/git submodule foreach --recursive sh -c "git config --local --name-only --get-regexp 'core\.sshCommand' && git config --local --unset-all 'core.sshCommand' || :"
/usr/bin/git config --local --name-only --get-regexp http\.https\:\/\/github\.com\/\.extraheader
http.https://github.com/.extraheader
/usr/bin/git config --local --unset-all http.https://github.com/.extraheader
/usr/bin/git submodule foreach --recursive sh -c "git config --local --name-only --get-regexp 'http\.https\:\/\/github\.com\/\.extraheader' && git config --local --unset-all 'http.https://github.com/.extraheader' || :"