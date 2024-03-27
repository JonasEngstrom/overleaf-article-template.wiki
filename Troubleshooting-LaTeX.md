If you are encountering problems with RStudio trying to run an Intel version of pandoc on your Apple Silicon machine, adding `Sys.setenv(RSTUDIO_PANDOC='/opt/homebrew/bin')` might help, provided that you have installed the latest version of pandoc using Homebrew. You might also have to update Live TeX while you’re at it. Run the following commands in bash:

```bash
echo "Sys.setenv(RSTUDIO_PANDOC='/opt/homebrew/bin')" >> .Rprofile
brew install pandoc
brew install livetex
```

If you don’t yet have Homebrew, see [these instructions](https://brew.sh). The simplest way to install Homebrew is by running the following command in bash:

```bash
/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"
```