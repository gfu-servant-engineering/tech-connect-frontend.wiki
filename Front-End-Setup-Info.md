This page will provide clearer, and more descriptive information pertaining to setting up the . As well as about how the setup an environment in order to start development on this repository and helpful tools that we have been using to assist in the project.

# Table of Contents
- [Basic Environment Setup](https://github.com/gfu-servant-engineering/tech-connect-frontend/wiki/Front-End-Setup-Info#basic-environment-setup)
  - [Cloning the Repository](https://github.com/gfu-servant-engineering/tech-connect-frontend/wiki/Front-End-Setup-Info#cloning-the-repository)
  - [Dependency Installation](https://github.com/gfu-servant-engineering/tech-connect-frontend/wiki/Front-End-Setup-Info#dependency-installation)
- [Useful Tools](https://github.com/gfu-servant-engineering/tech-connect-frontend/wiki/Front-End-Setup-Info#useful-tools)
  - [Sublime Text 3](https://github.com/gfu-servant-engineering/tech-connect-frontend/wiki/Front-End-Setup-Info#sublime-text-3)
    - [Plugins](https://github.com/gfu-servant-engineering/tech-connect-frontend/wiki/Front-End-Setup-Info#plugins)

# Basic Environment Setup
This will take you through a step-by-step setup on how you can begin working on the repository with a working environment on a specific OS.
## Linux Ubuntu

Node v12.x is required, use these commands do download and install:
```shell
$ curl -sL https://deb.nodesource.com/setup_12.x | sudo -E bash -
$ sudo apt-get install -y nodejs
```
We will also be using Yarn as the main package manager, install the latest stable version:
```shell
$ curl -sS https://dl.yarnpkg.com/debian/pubkey.gpg | sudo apt-key add -
$ sudo apt update && sudo apt install yarn
```
Next, clone the repository somewhere on your disk and install the necessary node packages:
```bash
$ git clone https://github.com/gfu-servant-engineering/tech-connect-frontend.git
$ cd tech-connect-frontend
$ yarn
```

Note: You must run `$ yarn` every time a new package is added to `package.json` to update your local packages in `node_modules`

The last step is placing a file with Auth0 environment variables to access the locally hosted webpage. For this, developers should have been invited to a shared LastPass folder with the information for this part. Find the 'Tech Connect - Environment Variables' in the LastPass folder and follow the directions listed.

Next, you must follow the [instructions for installing and running the backend repo](https://github.com/gfu-servant-engineering/tech-connect-backend/wiki/Backend-Setup-Info) and run the local backend *before* starting the frontend.

After that final step, you should be good to run `$ yarn develop` to bring up a live locally hosted webpage of the repository at http://localhost:8000/

You can also run `$ yarn build` to build the site and see if it compiled correctly.

## Other
### Cloning the Repository
- Thus far the simplest way to begin working on the front-end of this project is to clone the existing code and information onto you computer. This is really basic stuff and great for users to utilize, especially for those users who have little to no experience with any sort of git repository before.
- Your first step is to navigate to the repository page, and under the name of the repo there is a "Clone or download" button, just click that. Then click the icon next to the URL. Open up Git Bash(the ideal command program to use). Be sure to be in the current working directory you want the clone to be sent to on your computer. Then type in the prompt window "git clone" and paste in your URL that you copied. Press enter on your computer and then your local clone of the repository will be created.

### Dependency Installation
- A ReadMe file, along with extra licensing, guideline, and codes of conduct, helps the users communicate expectations and manage contributions to the project. Often times a ReadMe file will be the first thing a visitor should see when visiting the repository.
 - Typical information within a ReadMe file may include:
   - What the project does
   - Why the project is useful
   - How users can get started with the project
   - Where the users can look for help
   - Who maintains and contributes to the project

- In order to `yarn build` the site from the command prompt you need to be sure that you have the most current version of "nodejs" given that this is a crucial component of the system. You should double check that you are using the version 12.x for the build to work correctly. Node.js uses an event-driven I/O model that is efficient in the cases of use for data-intensive real-time applications that can run across distributed devices. Much like that of the Tech-Connect project. So making sure that the correct version is installed is vital to the build running correctly.
 
# Useful Tools

## Sublime Text 3
Having extra developmental tools are completely optional. Yet we have found some tools to help the project be much nicer and not seem completely daunting but make the process of work much more convenient going in the development phases.

- Sublime Text 3 is the most current version of Sublime Text. This is a lightweight, cross-platform code editor. Mainly known for its speed, ease of use, and readability. It also have the great capability of using Package Control and creating custom settings As a group we have been using the same IDE and have chosen this one to use.

### Plugins
- git-gutter
  - This is a nice add-one if you enable it. Git-gutter will show you which lines of code have been added, removed, or modified in the sign column of the editor.
- Babel
  - Enable Babel syntax highlighting for increased readability regarding our current code. The highlighter will assist in noticing key words that will influence the running of the code, as well as help the coder identify key spots within the inner workings of the lines.



