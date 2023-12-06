This is a list of software and services required to use [the template](https://github.com/JonasEngstrom/overleaf-article-template) along with some suggested reading for those wishing to learn more.

# Bash

[Bash](https://www.gnu.org/software/bash/) or a compatible shell is needed to run shell scripts, such as [`sync.sh`](https://github.com/JonasEngstrom/overleaf-article-template/blob/main/sync.sh). If you are running a [Linux](https://kernel.org) or [UNIX](https://www.opengroup.org/openbrand/register/) system (such as [macOS](https://www.apple.com/macos)) this should not be a problem. [LinuxCommand.org](https://linuxcommand.org) describes how to use Bash.

# Git

[Git](https://www.git-scm.com) provides the core functionality behind the template. On macOS Git is included with the [XCode](https://developer.apple.com/xcode/) command line tools, which need to be manually installed. Otherwise Git comes prepackaged with many operating systems, but can also be downloaded separately. The [GitHub Docs](https://docs.github.com/en/get-started/using-git/about-git) have an introduction to Git.

# GitHub

Since you are reading this wiki, chances are you are already familiar with [GitHub](https://github.com). If not, [their own documentation](https://docs.github.com) explains how to get started.

# GitHub Command Line Tools

The [GitHub Command Line Tools](https://cli.github.com) are not strictly necessary but can speed up some aspects of working with the template. The [GitHub CLI Manual](https://cli.github.com/manual/) lists the available commands, while the [Getting Started section](https://docs.github.com/en/get-started) of the GitHub docs descries how the commands might be used.

# Overleaf

Git integration is an [Overleaf premium feature](https://www.overleaf.com/learn/how-to/Overleaf_premium_features#Git_and_GitHub_integration), which means that at least the person starting a new project with the template needs to have a paid subscription. Overleaf also has many helpful [LaTeX guides](https://www.overleaf.com/learn/latex/Learn_LaTeX_in_30_minutes).

# Python

[Python](https://www.python.org) is used by Git hooks in the template. While the user ideally should not have to deal with the scripts themselves, familiarity with the language may be helpful as it can also be used in R Markdown documents. For those with prior programming experience a read through of the [Python Docs Tutorial](https://docs.python.org/3/tutorial/index.html) will be enough. For complete beginners [DataCamp](https://www.datacamp.com/tracks/skill) offers several learning paths—see also the note on discounts under [R](#R).

# R

[R](https://www.r-project.org) is required to run RStudio and R Markdown. [DataCamp](https://www.datacamp.com/learn/r) has several good R learning paths. Discounts and extended free trial periods are often offered, e.g. by [Microsoft](https://learn.microsoft.com/en-us/visualstudio/subscriptions/vs-datacamp).

# R Markdown

[R Markdown](https://rmarkdown.rstudio.com) is the language used to write documents including graphics that can then be exported as LaTeX and synced to Overleaf using the template. The language is simple enough to be used by a beginner with a [cheat sheet](https://www.rstudio.com/wp-content/uploads/2015/02/rmarkdown-cheatsheet.pdf) but there is also more [thorough documentation available](https://bookdown.org/yihui/rmarkdown).

# RStudio

[RStudio](https://www.rstudio.com) is not required but highly recommended for running R Markdown. [RStudio Education](https://education.rstudio.com/learn/beginner/) has some suggested reading for the fledgling R user.