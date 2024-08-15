After [[having set up your new article|Setup:-New-Article]] you will probably want to work according to the [GitHub Flow](https://docs.github.com/en/get-started/quickstart/github-flow) (👈 read this page before reading this wiki page, it will make the following easier to understand). This wiki page describes what the GitHub flow would look like using [the template](https://github.com/JonasEngstrom/overleaf-article-template).

The following steps make use of [Git](https://www.git-scm.com) and the [GitHub Command Line Tools](https://cli.github.com) and assumes you have installed them and that you have logged in. You will be prompted to log in the first time you run the GitHub Command Line Tools.

The following commands are all run in the terminal prompt, in the local repository directory.

**NB!** Do not run the [`sync.sh`](https://github.com/JonasEngstrom/overleaf-article-template/blob/main/sync.sh) script while on a branch separate from `main`. You can still share the PDF files generated in the overleaf directory if you want comments, or ask any coauthors that have access to the [GitHub](https://github.com) repository to [knit](https://yihui.org/knitr/) the [R Markdown](https://rmarkdown.rstudio.com) file themselves.

# Create a Branch

```bash
git checkout -b <new-branch-name>
```

# Make Changes and Push New Branch

## Staging Files for Commit

```bash
git add -A
```

## Commit Changes

```bash
git commit -m "Commit message."
```

## Push Changes

```bash
git push origin <new-branch-name>
```

# Create a Pull Request

```bash
gh pr create
```

# Merge Pull Request

```bash
gh pr merge 1
```

If there are several unmerged pull requests, you can use the following command to find out what number your pull request has:

```bash
gh pr list
```

# Delete Branch

The `gh pr merge` command will ask you whether you want to delete local and remote branches. Choose yes.

# Sync with Overleaf

Synd with [Overleaf](https://www.overleaf.com) by running the following command, when back om `main`:

```bash
./sync.sh
```

# Using GitHub Command Line Tools to Create Branches

To create a new branch from an issue using GitHub Command Line Tools follow the steps below.

## Find Out the Issue’s Number

```bash
gh issue list
```

## Create a New Branch and Name it

```bash
gh issue develop 43 -cn branch-name
```

Pull requests are created and merged as described above, under [Create a Pull Request](#create-a-pull-request) and the following sections.