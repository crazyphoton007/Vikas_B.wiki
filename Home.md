    - name: Install R packages
      run: |
        Rscript -e "install.packages('remotes')"
        Rscript -e "remotes::install_cran('rsconnect')"
