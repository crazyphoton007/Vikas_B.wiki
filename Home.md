name: Deploy RShiny App to RStudio Connect

on:
  push:
    branches:
      - main  # trigger CI/CD on push to the main branch; adjust if your primary branch is named differently

jobs:
  deploy:
    runs-on: ubuntu-latest

    steps:
      - name: Checkout code
        uses: actions/checkout@v2

      # Setup R environment
      - name: Setup R
        uses: r-lib/actions/setup-r@v1

      # Install rsconnect package
      - name: Install rsconnect
        run: Rscript -e 'install.packages("rsconnect")'

      # Deploy to RStudio Connect
      - name: Deploy to RStudio Connect
        run: Rscript .github/scripts/deploy.R
        env:
          RSC_API_KEY: ${{ secrets.RSC_API_KEY }}
