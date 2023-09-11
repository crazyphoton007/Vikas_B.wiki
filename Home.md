Run Rscript .github/scripts/deploy.R
  Rscript .github/scripts/deploy.R
  shell: /usr/bin/bash -e {0}
  env:
    R_LIBS_USER: /home/runner/work/_temp/Library
    TZ: UTC
    _R_CHECK_SYSTEM_CLOCK_: FALSE
    NOT_CRAN: true
    GITHUBCONNECT_API_KEY: ***
    AWS_ACCESS_KEY_ID: ***
    AWS_SECRET_ACCESS_KEY: ***
    AWS_DEFAULT_REGION: us-east-1
Installing package into ‘/home/runner/work/_temp/Library’
(as ‘lib’ is unspecified)
also installing the dependency ‘curl’

trying URL 'https://cloud.r-project.org/src/contrib/curl_5.0.[2](https://github.com/bayer-int/CFP_4.6.X/actions/runs/6152641948/job/16695155496#step:6:2).tar.gz'
Content type 'application/x-gzip' length 714170 bytes (697 KB)
==================================================
downloaded 697 KB

trying URL 'https://cloud.r-project.org/src/contrib/rsconnect_1.1.0.tar.gz'
Content type 'application/x-gzip' length 46526[3](https://github.com/bayer-int/CFP_4.6.X/actions/runs/6152641948/job/16695155496#step:6:3) bytes ([4](https://github.com/bayer-int/CFP_4.6.X/actions/runs/6152641948/job/16695155496#step:6:4)[5](https://github.com/bayer-int/CFP_4.6.X/actions/runs/6152641948/job/16695155496#step:6:5)4 KB)
==================================================
downloaded 454 KB

* installing *source* package ‘curl’ ...
** package ‘curl’ successfully unpacked and MD5 sums checked
** using staged installation
Package libcurl was not found in the pkg-config search path.
Perhaps you should add the directory containing `libcurl.pc'
to the PKG_CONFIG_PATH environment variable
No package 'libcurl' found
Package libcurl was not found in the pkg-config search path.
Perhaps you should add the directory containing `libcurl.pc'
to the PKG_CONFIG_PATH environment variable
No package 'libcurl' found
Using PKG_CFLAGS=
Using PKG_LIBS=-lcurl
--------------------------- [ANTICONF] --------------------------------
Configuration failed because libcurl was not found. Try installing:
 * deb: libcurl4-openssl-dev (Debian, Ubuntu, etc)
 * rpm: libcurl-devel (Fedora, CentOS, RHEL)
If libcurl is already installed, check that 'pkg-config' is in your
PATH and PKG_CONFIG_PATH contains a libcurl.pc file. If pkg-config
is unavailable you can set INCLUDE_DIR and LIB_DIR manually via:
R CMD INSTALL --configure-vars='INCLUDE_DIR=... LIB_DIR=...'
-------------------------- [ERROR MESSAGE] ---------------------------
<stdin>:1:10: fatal error: curl/curl.h: No such file or directory
compilation terminated.
--------------------------------------------------------------------
ERROR: configuration failed for package ‘curl’
* removing ‘/home/runner/work/_temp/Library/curl’
ERROR: dependency ‘curl’ is not available for package ‘rsconnect’
* removing ‘/home/runner/work/_temp/Library/rsconnect’

The downloaded source packages are in
	‘/tmp/RtmpepkL[8](https://github.com/bayer-int/CFP_4.6.X/actions/runs/6152641948/job/16695155496#step:6:8)K/downloaded_packages’
Warning messages:
1: In install.packages("rsconnect") :
  installation of package ‘curl’ had non-zero exit status
2: In install.packages("rsconnect") :
  installation of package ‘rsconnect’ had non-zero exit status
Error: Error in library(rsconnect) : there is no package called ‘rsconnect’
Execution halted
Error: Process completed with exit code 1.