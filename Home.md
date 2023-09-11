name: Deploy RShiny App

on:
  push:
    branches:
      - main  # or whichever branch you want to trigger on

jobs:
  deploy:
    runs-on: ubuntu-latest

    steps:
      - name: Check out code
        uses: actions/checkout@v3  # Update this action

      - name: Setup R
        uses: r-lib/actions/setup-r@v2  # Update this action
        with:
          r-version: 4.1.0  # Choose a well-supported version, you can change it as required

      - name: Install dependencies
        run: |
          Rscript -e "install.packages('rsconnect', dependencies = TRUE)"

      - name: Deploy to RStudio Connect
        run: Rscript .github/scripts/deploy.R
        env:
          RSCONNECT_API_KEY: ${{ secrets.RSCONNECT_API_KEY }}
