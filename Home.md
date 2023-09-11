name: Deploy RShiny App to rsconnect

on:
  push:
    paths-ignore:
      - 'README.md' # This ensures the workflow does not run when only README.md is changed. 

jobs:
  deploy:
    runs-on: ubuntu-latest
    if: "! contains(github.event.head_commit.modified, 'README.md')" # Don't run the job if only README.md was modified

    steps:
    - name: Checkout code
      uses: actions/checkout@v2

    - name: Set up R
      uses: r-lib/actions/setup-r@v2
      with:
        r-version: '4.0.3' # Update this if you want to use a different version.

    # Cache R packages
    - name: Cache R packages
      uses: actions/cache@v2
      with:
        path: ${{ env.R_LIBS_USER }}
        key: r-${{ hashFiles('DESCRIPTION') }}
        restore-keys: r-

    - name: Install essential and required dependencies
      run: |
        packages <- c("remotes", "rsconnect")
        new.packages <- packages[!(packages %in% installed.packages()[,"Package"])]
        if(length(new.packages)) install.packages(new.packages, Ncpus = 2)

    - name: Deploy to rsconnect
      env:
        GITHUBCONNECT_TOKEN: ${{ secrets.GITHUBCONNECT_TOKEN }}
        GITHUBCONNECT_SECRET: ${{ secrets.GITHUBCONNECT_SECRET }}
        AWS_ACCESS_KEY_ID: ${{ secrets.AWS_ACCESS_KEY_ID }}
        AWS_SECRET_ACCESS_KEY: ${{ secrets.AWS_SECRET_ACCESS_KEY }}
        AWS_DEFAULT_REGION: 'us-east-1' # or whatever your default region is
      run: Rscript .github/scripts/deploy.R
