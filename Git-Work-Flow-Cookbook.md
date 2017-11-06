# Git Work Flow Cookbook

## Introduction

This is a simple initial recipe to get started with the **git** workflow for our ST4SE project.

Most access is via a standard web browser. The ones that work best are Mozilla FireFox and Google Chrome.

## Web Tools

### GitHub Itself

1. Register a user account on [GitHub](https://github.com), and send an e-mail with your **GitHub** username to Hans Peter.
2. You should receive back a mail with an invitation to join the ST4SE repositories and team.
3. Follow the instructions and navigate to the ST4SE _organization_ at [https://github.com/st4se](https://github.com/st4se).
4. Move on the the [playground](https://github.com/st4se/playground) repository. This is were we will do the first exercises.

We'll use GitHub for version controlled sharing and distribution of source code, documentation, wiki and any other relevant data, as well as for basic collaboration features like issue tracking, branching and pull requests.

As a convention we will have two main branches in each repository:
* The "master" branch which contains the latest _production or operational release_, and possible bug fixes needed for operational use. Each release is marked with a so-called _tag_ which follows a naming convention and numbering scheme in accordance with [Semantic Versioning](http://semver.org/), e.g. "v2.3.12".
* The "development" branch on which new features and improvements are being developed and tested.

### ZenHub

The next tool to enable is **ZenHub**, which is also a web app, running in a browser. **ZenHub** runs on top of the **GitHub** user interface and adds nicely integrated agile project management and software engineering support.

1. Navigate to [ZenHub](https://www.zenhub.com/) and sign up with the primary e-mail address that you used to register on **GitHub**.
2. After you have received their welcome message, navigate down on the the main **ZenHub** page, and install the _ZenHub Browser Extension_ by clicking on its label, as in the screenshot below: ![ZenHub Browser Extension](https://github.com/st4se/playground/blob/master/images/ZenHub-Browser-Extension.PNG)  
   Note: This only works with FireFox or Chrome.
3. Upon successful installation, you should now see in your browser -- when pointing to [https://github.com/st4se/playground](https://github.com/st4se/playground) an additional **Boards** tab, like in the screenshot below.  
![ZenHub Boards Tab](https://github.com/st4se/playground/blob/master/images/ZenHub-Boards-Tab.PNG)
4. This is the agile [Kanban Board](https://en.wikipedia.org/wiki/Kanban) that we will use to drive our workflow.

#### The ZenHub Agile Workflow

1. Newly raised issues -- through the [Issues Tab](https://github.com/st4se/playground/issues) -- will appear in the leftmost "New Issues" column.
2. Issues can then be moved -- by drag-and-drop -- to the "Icebox" or "Backlog" column. The "Icebox" is meant for parking issues of no immediate concern. In the "Backlog" issues to be addressed in the next "Sprint" (i.e. fixed time-boxed period of work of e.g. 4 weeks) can be grouped by _Milestone_. For each "Sprint" a new _Milestone_ is created, using the green "+" button on the right hand side of the board. From the "Backlog" team members can pick issues (tasks) to work on, by becoming the assignee for that issue.
3. The assignee starts working on the issue by dragging it into the "In Progress" column. At the same time he/she creates a new branch in the working repository. By convention this branch is named as "task-<issue#>" and taken from the "development" branch.  
4. Then when he/she considers the issue completed it is moved to "Review/QA", after which the work is reviewed and possibly commented by another team member.
5. When all goes well, and the review comments have been addressed, a _Pull Request_ is raised for branch "task-<issue#>". One of the team administrators then checks that all quality checks / rules are adhered to, and merges the branch back into the main "development" branch. At this point the issue is moved to "Done".

## Working with Git

In the web view of a GitHub repository the content is show under the "Code" tab. However, normally we work with a local replica of the code of interest on our local computer. In order to work smoothly with that code -- which as said includes source code, but also any other documents, files or data put under version control -- one needs a _Git Client_ tool on the local computer. There exist many of such tools, ranging from the bare bones (very powerful but terse) _git_ command line tool to more user-friendly GUI tools. See the [main Git site](https://git-scm.com) for detailed info on _git_ itself and [awesome git tools](https://github.com/dictcp/awesome-git) for a good overview of tools, most of which are free and open source.

In my experience on Windows the most easy-to-use tools to start with are:
* [TortoiseGit](https://tortoisegit.org/) which integrates with the Windows Explorer file manager, and,
* [GitExtensions](https://gitextensions.github.io/).

For the exercise below it is assumed that you have downloaded and installed _TortoiseGit_.

### Exercise 1 - Clone the st4se/playground repository to your local machine

1. Create a working folder on a harddisk, e.g. `C:\_repos_git_tutorial`.
2. Right-click on the folder, and find the _TortoiseGit_ context menu `Git Clone...` and select it.  
   ![TortoiseGit Git Clone context](https://github.com/st4se/playground/blob/master/images/tortoisegit-git-clone.png)
3. In the displayed dialog put `https://github.com/st4se/playground.git` in the URL field, and click the `OK` button.  
   ![TortoiseGit Git Clone dialog](https://github.com/st4se/playground/blob/master/images/tortoisegit-clone-dialog.PNG)  
   For the first time, you will be prompted for your GitHub credentials, and then the clone will be created on your local file system, in the folder specified in the `Git Clone dialog`.
4. Browse the folder and its contents and check that it is the same as on GitHub at [https://github.com/st4se/playground](https://github.com/st4se/playground).

### Exercise 2 - Make a modification, commit it to your local git repo and push it back to the playground repository at GitHub

1. Find the file `core-team.txt`, and open it in any editor or Notepad.
2. Add your name in the file and save it.
3. Right-click on the filename and select the _TortoiseGit_ context menu `Git Commit -> "master" ...`.
4. In the dialog that opens, in the `Message` box at the top write a message describing your change.
5. Subsequently, select the `Commit & Push` button at the right-bottom corner, and click it.
6. If everything goes well, the modified file is now being committed to your local "playground" git repository and pushed to the `origin` "playground" repository on GitHub.
7. In the web browser check that indeed on GitHub the `core-team.txt` is now the one containing your modification and check that your commit with your log message is also present.
8. Repeat some other changes to the same file, or create new file and try to commit and/or push that one too.

### More information

* A more extensive tutorial on the use of GitHub is available at the [GitHub Guides](https://guides.github.com/activities/hello-world/).
* Getting started info from ZenHub is available at e.g. [Project Management with ZenHub](https://www.zenhub.com/guides/project-management-with-zenhub) and [Setup ZenHub Boards](https://www.zenhub.com/guides/setup-my-zenhub-boards).



