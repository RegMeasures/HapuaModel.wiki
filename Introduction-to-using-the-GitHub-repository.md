I am using the GitHub [issues](../../issues) and [projects](../../projects) functionalities to plan the development of HapuaModel and make notes regarding problems which need resolving or ideas for how to do things. I am also using the [wiki](../) functionality to document the model. Below is a brief guide to git terminology/functionality, how I am using it in the development of HapuaModel, and how you can interact with it to comment/suggest improvements/report bugs etc.

## Git & GitHub
**Git** is a version control system - the source code for HapuaModel is stored using git. The main advantage to using a version control system such as git is that it tracks changes to the code in an easy to manage way. There are several other widely used version control systems (such as Subversion (SVN), Mercurial, etc). 

**GitHub** is a web-based hosting service for version control using Git. GitHub is free to use for open-source projects (such as HapuaModel). The source code for HapuaModel is stored online in a GitHub repository at: https://github.com/RegMeasures/HapuaModel/

## Projects
I am using GitHub's [projects](../../projects) functionality as to keep track of progress and maintain lists of model developments I need to complete for different broad areas of HapuaModel. Within each project tasks (issues) are labelled "To do", "In progress" or "Done".

## Issues
[Issues](../../issues) describe specific tasks for model development, bugs which need fixing, nice-to-have enhancements, etc. Issues are the best place to ask questions, record notes or discuss things. Most issues are assigned to specific projects, and the [projects](../../projects) page is probably the best place to find specific issues. Issues can be cross-referenced from comments, commits or other issues using the hash symbol followed by the issue number, which will automatically get turned into a hyperlink, e.g. [#14](../../issues/14). It's possible to reference specific GitHub users (so they get notified by email), for example to ask a question, using the @ symbol followed by their username, e.g. @RegMeasures or @cochrane01. Creating a username for yourself and logging in will make it easier to interact with model development.

## Commits
A "commit" is a set of changes to model source code which have been saved to a version control repository. Each commit has an accompanying comment describing the changes. In GitHub each commit is identified by an automatically generated unique string such as [c4a118b9092afd9c2434711048e1ede0fa053c34](../../commit/c4a118b9092afd9c2434711048e1ede0fa053c34), often abbreviated with its first 7 characters. All the commits for HapuaModel are listed at [here](../../commits). Commits can be linked to specific issues in their comments. Commits can be cross-referenced from issues, comments or other commits by using the first 7 digits of their unique ID, which will automatically get turned into a hyperlink, e.g. [c4a118b](../../commit/c4a118b).

## Wiki
The HapuaModel [wiki](../) contains documentation explaining the model and how to use it. It is a work in progress. Feel free to make edits/improvements/additions, or to create an issue to identify something which I need to improve.

## Notes on formatting
All GitHub issues, commits, wiki pages etc are written in plain text and use "markdown" for formatting. There are many online guides and cheat-sheets for how to use markdown such as https://guides.github.com/features/mastering-markdown/.
