Listening on http://127.0.0.1:7050
git: 'addtest.R' is not a git command. See 'git --help'.
Warning in system(paste0("git add", input$file_selector), intern = TRUE) :
  running command 'git addtest.R' had status 1
Warning in system(paste0("git commit -m '", input$commitMessage, "'"), intern = TRUE) :
  running command 'git commit -m ''' had status 1
error: src refspec master does not match any.
error: failed to push some refs to 'git@github.com:vikas-bayer/Myproject.git'
Warning in system("git push origin master", intern = TRUE) :
  running command 'git push origin master' had status 1