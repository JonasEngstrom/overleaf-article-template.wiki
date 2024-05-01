1. Log into [Overleaf](https://www.overleaf.com/)

2. Click *New Project* in the upper left-hand corner.

3. Choose *Blank Project*.

4. Give it a name and click *Create*.

5. If you want to use [Zotero](https://www.zotero.org) or [Mendeley](https://www.mendeley.com) for automatic reference management, click the paper icon with the tool tip *New File* in the upper left-hand corner and choose *From Zotero* or *From Mendeley* as appropriate. Keep the name of the file as *references.bib*. Choose *[BibLaTeX](https://github.com/plk/biblatex)* as format (although *[BibTeX](https://tug.org/bibtex/)* should also work.) Click *Create*.

> [!TIP]
> If GitHub Command Line tools are installed, [this script](https://github.com/JonasEngstrom/overleaf-article-template/blob/main/setup_new_article.sh) can be run to speed up the following steps. Just download the script to the desired parent directory and run the command `./setup_new_article.sh <desired_project_name> "<Overleaf URL>"`. For instructions on how to find the Overleaf URL, see steps 15-17 below. The script file can be deleted, once it has been run." To download the script directly from the terminal the following command can be used `curl -OL https://raw.githubusercontent.com/JonasEngstrom/overleaf-article-template/main/setup_new_article.sh`.

6. In a new web browser tab go to <https://github.com/JonasEngstrom/overleaf-article-template/generate>.

7. Give the repository a name and choose whether you want it to be public or private.

8. Click *Create repository*.

9. Click the *Code* button.

10. Copy the HTTPS or SSH link.

11. Open a terminal prompt.

12. Navigate to the directory where you want to store your project.

13. Run the commands:
    ```bash
    git clone --recursive <paste link copied from GitHub here> <desired name of local directory>
    cd <name of the newly cloned directory>
    ```

14. If you have not previously used [Git](https://www.git-scm.com) with Overleaf, follow the [[steps described here|Setup:-Overleaf-Credentials]] first. Note that this only needs to be done once (and again when the authentication token expires after a year).

15. Go back to the Overleaf tab of the web browser.

16. Click *Menu* in the upper left-hand corner.

17. Copy the link under *Git authentication tokens* (i.e. the one containing an @ symbol). Make sure **not** to copy the preceding `git clone`.

18. Go back to the terminal prompt and run the command (note that the message *Initial commit.* can be changed to your liking):
    ```bash
    ./sync.sh "Initial commit."
    ```

19. When prompted `Enter Overleaf SSH or HTTPS address:`, paste the link copied from Overleaf and press enter.

20. You should now be ready to use your new project in [RStudio](https://www.rstudio.com), by opening `main.Rproj`. The article text is in the [R Markdown](https://rmarkdown.rstudio.com) file `main.Rmd`. To stage and commit files to both [GitHub](https://github.com) and Overleaf, simply run the `sync.sh` script again, using the command under step 18 above. Note that you need to run [knitr](https://yihui.org/knitr/) inside RStudio before running `sync.sh` for changes to show up on Overleaf.

> [!NOTE]
> Do not give co-authors write access on Overleaf, but rather add them to the project on GitHub, to avoid having merge conflicts break synchronization.

> [!IMPORTANT]
> If you want your article to not be licensed under an MIT license, remember to change the `LICENSE` file before adding any original work.

# Protecting the Main Branch

If you want to protect the main branch, so that that all commits to `main` require a pull request from another branch (which is probably a good idea if there are more than one authors), you can follow the steps below.

> [!NOTE]
> Branch protection rules will not be enforced for private repositories, unless you have an Enterprise or Team plan.

1. Go to the repository on GitHub.

2. Click *Settings*.

3. Click *Branches*.

4. Click *Add branch protection rule*.

5. Make sure that the *Branch name pattern* box says `main`.

6. Check *Require a pull request before merging*.

7. Check *Do not allow bypassing the above setting*.

8. Click *Save changes*.

Now, working according to the [[GitHub Flow|Following-the-GitHub-Flow]] should be more straight forward.