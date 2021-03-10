# Version Control
Version control is mostly used by developers to back up and share versions of software. It's possible to go back to previous if something goes wrong during development. It is a must for big development teams to use version control for projects, the risks are to high for code to get lost or stop working.

## Git
Is software that tracks changes to files within a directory (repository), these files can be saved in multiple places so that backups are always available. It mostly used by development teams to share code and makes sure that things don't become a mess. And if it does become a mess there's always a backup ready for every step that changes took place, this way nothing gets lost. Git is used in the terminal with commands, there are also GUI alternatives.

### Cloning
`git clone https://website.com/linktomyrepo.git`
Cloning copies a git repository (directory with files) to your machine, where you can view and change files. If you clone a repository it's not necessary linked to the repository you cloned from.

### Fetching and Pulling
`git fetch https://website.com/linktomyremoterepo.git`
`git pull https://website.com/linktomyremoterepo.git`
When changes are made in the remote repository your repository is linked to you can fetch or pull the changes made so you're up to date with the rest. Use `fetch` if you don't want to merge your local files with the changes made and want to check everything first. `pull` is more aggressive and merges the files immediately.

### Committing and Pushing
`git push https://website.com/linktomyremoterepo.git`
When you have made changes to the files and want to back it up use `commit` to first backup locally and after that `push` to send the changes to the remote repository so it's also backed up online.

## GitHub
This is an online platform that hosts remote repositories. Many developers back their code up on GitHub, since GitHub is a website you can also manage your repository with a GUI (graphical) instead of CLI (commands in terminal). A lot of open-sources applications are also shared on GitHub. Since GitHub is really popular there are many plugins for applications to link with a GitHub remote repository without having to use CLI.

### Resources
Atlassian. (n.d.). Git Remote | Atlassian Git Tutorial. Retrieved 10 March 2021, from https://www.atlassian.com/git/tutorials/syncing