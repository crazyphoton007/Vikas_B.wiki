ubuntu@run-64ff3be836a5210a78ac6fab-mwmds:/mnt/CFP_4.6.X$ ssh -T git@github.com
The authenticity of host 'github.com (140.82.112.3)' can't be established.
ECDSA key fingerprint is SHA256:p2QAMXNIC1TJYWeIOttrVc98/R1BUFWu3/LiyKgUfQM.
Are you sure you want to continue connecting (yes/no)? yes
Warning: Permanently added 'github.com,140.82.112.3' (ECDSA) to the list of known hosts.
Hi vikas-bayer! You've successfully authenticated, but GitHub does not provide shell access.
ubuntu@run-64ff3be836a5210a78ac6fab-mwmds:/mnt/CFP_4.6.X$ git remote -v
origin  https://github.com/bayer-int/CFP_4.6.X.git (fetch)
origin  https://github.com/bayer-int/CFP_4.6.X.git (push)
ubuntu@run-64ff3be836a5210a78ac6fab-mwmds:/mnt/CFP_4.6.X$ git remote set-url origin git@github.com:bayer-int/CFP_4.6.X.git
ubuntu@run-64ff3be836a5210a78ac6fab-mwmds:/mnt/CFP_4.6.X$ git fetch origin
Warning: Permanently added the ECDSA host key for IP address '140.82.113.3' to the list of known hosts.
ERROR: The `bayer-int' organization has enabled or enforced SAML SSO. To access
this repository, you must use the HTTPS remote with a personal access token
or SSH with an SSH key and passphrase
that has been authorized for this organization. Visit
https://docs.github.com/articles/authenticating-to-a-github-organization-with-saml-single-sign-on/ for more information.

fatal: Could not read from remote repository.

Please make sure you have the correct access rights
and the repository exists.