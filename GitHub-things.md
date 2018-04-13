## Helpful GitHub commands & links

There are two main ways that GitHub allows for collaborating: 1. command line *git* and 2. *GitHub Desktop*. Learning command-line *git* is recommended for those who wish to implement a version control system for research, etc. However, for a first-time and occasional user of GitHub who works on a Mac or PC we recommend *GitHub Desktop*. You should read through everything below regardless of what you decide to use and also be sure to have a [GitHub account](https://github.com/) before starting. If you are completely unfamiliar with GitHub then watch this [informercial](https://www.youtube.com/watch?v=w3jLJU7DT5E).

*Remember: when in doubt, ask the Google machine, then ask a person*

---

### The Basics of command-line git
* From Will's [master repository](https://github.com/willpearse/natdb), click the "fork" button in the upper right hand of the screen to create your own fork of NaTDB
* Cloning your new repository is easy!

        git clone https://github.com/yourUserName/natdb.git
* Once you've cloned the NaTDB repository to your computer, you'll need to be frequently committing and pushing your edits:

        git commit -am "message about commit"
        git push
* You can also use `git status` to see what needs to be committed or pushed.
* Other useful commands include:

        git add filename

#### Merging Repositories
* When you're ready to merge from the master repository, follow the instructions on [merging an upstream repository into your fork](https://help.github.com/articles/merging-an-upstream-repository-into-your-fork/)
* This page from GitHub on [collaborating issues and pull requests](https://help.github.com/categories/collaborating-with-issues-and-pull-requests/) has a lot of information to wade through, but can be very helpful with learning how to merge and such.

---
### The Basics of GitHub Desktop
* First, install [GitHub Desktop](https://desktop.github.com/) 
* Then go online to Will's [master repository](https://github.com/willpearse/natdb), click the "fork" button in the upper right hand of the screen to create your own fork of NaTDB. Make sure you are logged in to GitHub when you do this.
* Now you need to clone \(i.e., copy\) your forked version of NaTDB to your computer. In *GitHub Desktop* Go to *File -> Clone repository*. Under the *GitHub.com* heading you should see yourUserName\\natdb. This is your forked repository of NaTDB. Click on the repository, decide what folder you want to save the local copy \(the default directory is ..\\GitHub\\natdb\), and then click the **Clone** button. 
* Now all of the R code for NaTDB is locally stored on your computer.
* The R code that contains the download functions is the file ``downloads.R`` in the folder R. You will put your new download function in this file.
* **Commit**: Once you make and save a code edit, *GitHub Desktop* will automatically show the edits that you made to the code. In the bottom left hand of the window you will see the Commit box. When you Commit you must summarize and describe your changes. The Summary is just a title for the changes, “Fixed two Errors” for example. The Description is what you write to better describe what you fixed. All committing does is just prepare for uploading \(i.e., pushing\) the file online. 
* **Push**: Push your changed R file to your forked repository online. Push means that your local forked copy is uploaded to GitHub. 
* As you make edits to ``downloads.R`` you will want to frequently commit and push your edits back to your Origin stored online \(i.e., Origin is what a forked repository is called\). Doing this makes sure that you do not lose any of your changes.
* **Pull Request**: Finally, make a Pull request to notify Will that you have a download function that you want him to include in NaTDB. You do this online. Go to your Orign and click on the button **New pull request**. Then make sure that the changes you made are clear, and click the green button marked **Create pull request**. and follow any instructions.