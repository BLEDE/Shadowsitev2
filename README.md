# Shadowsite v2 README
## SETUP

### Terminal
In VSCode the shortcut to pull up or down terminal is `Ctrl + backtick`

### Git
Best practice is to keep track of the project as it changes, and a great tool for that is git.
Let's start it up in this project folder with `git init` in console.
Once you are comfortable with your current progress, and want to save the state, 
you can add items to be ready for commit - `git add .` (git add all files)
or - `git add example.file example2.file` for a more surgical add

Then - commit!
`git commit -m "It's me, the inital commit"`

#### Remote Repo (Github)
Generally we have a few branches:
**main** - only for full releases
**develop** - the main branch we merge changes to
**individual branches** - what a person may work on, and save work to. 
Once work in this branche is ready, we want to create a Pull Request (PR) to develop, and ensure that
another team member has reviewed it before merging. 

To add a remote repository - we start by pointing our local repo to it:
`git remote add origin https://github.com/username/git-repo.git`
This now has us pointing our local repository to the remote one, and locally we now refer to it as "origin"
`git checkout -b my-new-branch` creates and swaps to the freshly created my-new-branch
`git push origin my-new-branch` pushes the current commits from a local branch to origin

`git remote -v` will allow you to see a list of all remotes, with associated names

#### Useful git commands
`git branch` see local branches
`git checkout my-branch` swap to a branch
`git branch -d my-branch` deletes a branch, good for cleaning up branches already merged to develop

### Gitignore
In order for us to not include sensitive files, or files that are not relevant to the proejct, but
may have been included as part of package dependencies, we create a gitignore which will not consider
these files when uploading to github or when keeping track of project state.

### nvm
**nvm** will need to be installed as a node version manager.
**node** is the environment that allows you to run javascript outside of a web browser.
By using nvm, you can ensure that you controll which project is using which version of node, 
and allow for a much easier process of swapping versions when necessary.
This is much cleaner than installing node globally. 

There are a number of ways to install nvm.
`nvm install node` will install the most recent version of node
`node --version` will show the version currently being used 
`nvm list` will show all available node versions installed

We will want to ensure that this project always uses its own version of node.
To set this, we can create a .nvmrc file in root, which will declare the node version for this project.
Then, whenever we need to swap to the node version for this project, we can simply enter the command 
`nvm use`
and node should swap to this version.
For this project, we will use the most up to date stable node version as of 8/27/25 - **24.7.0**

### pnpm
**pnpm** is a newer tool that functions similarily to npm, the most popular package manager.
However, this one is significantly faster, uses less disk space, and isolates dependencies
Interestingly enough, node only comes with npm, so we will need to use npm to install pnpm.
Instead of starting with the classic `create-react-app` we will be going for a much more lightweight, modern approach as follows.
```# Install pnpm globally
    npm install -g pnpm

    # Initialize project
    pnpm init

    # Install only essential React dependencies
    pnpm add react react-dom

    # Install minimal development dependencies
    pnpm add -D @vitejs/plugin-react vite
```
-D tells pnpm that vite is only needed during development, not in prod.
vite uses a library esbuild, which runs a postinstall script to run properly.
pnpm blocks postinstall scripts by default as a security measure, but tells you how to enable
any one of your choosing from a list.
It will be best to allow esbuild, a widley trusted source and vite dependency.

## FILE STRUCTURE

Great! Now we are in a position to begin setting up the structure, and then develop.
We can do something like create the following files and folders:
```
    src
    |--main.jsx
    |--App.jsx
    |--App.css
    index.html
    vite.config.js
```
### vite.config.js
In this file we configure vite to understand React JSX syntax

### index.html
Here we initialize the main html file - "root" is where React will inject the entire application

### src/main.jsx
After finding "root", this file will allow React to "take over" the HTML page and render the "app"

### src/App.jsx
Finally, the app itself. 
Uses JSX, which looks like HTML but has the capabilities of javscript.

### Updating package.json
We add some extra entries under "scripts"
These are what are executed after pnpm - so running pnpm test (default included script) runs the test script
**pnpm dev** starts a development server with hot reload
**pnpm build** creates optimized production build
**pnpm preview** preview the production build locally

SO - in order to test and see what our scripts currently amount to in dev, we just need to start up
`pnpm dev` then follow the localhost url provided.
Once you are done, you can close the server in console with the classic stop command - `Ctrl + C`
