This page gives a quick introduction on how to get your development environment set up using sampctl and how to structure your project folders and files. Don't worry, we'll go step by step.

## Workspace

If you don't already have a dedicated workspace for your Pawn/SA:MP/open.mp-related projects, I strongly suggest you make one. It's common practice anyway and keeps everything clean and organized. For example, you could create a directory `C:/Users/<username>/PawnProjects`. Inside your workspace directory, create a new folder for your new project, like `my-awesome-gamemode`.

Now, open your Visual Studio Code Editor and open your project folder such that it appears on the left-hand side. Right now, there is nothing in there, but that's going to change soon enough.

## Folder Structure

Once you have created your project folder, use the command line to navigate to it (`cd <path>`) and initialize a new sampctl package using the following command:

```
sampctl package init
```

This runs you through a setup wizard for your project. It should look something like this:

```
Preferred package format json
Your Name - If you plan to release, must be your GitHub username. <your-github-username>
Package Name - If you plan to release, must be the GitHub project name. <project-name>
Add a .gitignore and .gitattributes files? Yes
Add a README.md file? Yes
Select your text editor vscode
Add standard library dependency? Yes
Scan for dependencies? Yes
Initialise a git repository? Yes
Add a .travis.yml for unit testing? No
No .pwn or .inc files - enter name for new script main.pwn
```

You'll see sampctl spitting out stuff into the console log. This is the package manager making sure all necessary dependencies files for SA:MP are downloaded. Also, you'll notice that your project folder isn't empty anymore.

![](https://i.ibb.co/7CbW4bw/ModPawn1.png)

You don't need to care too much about what each and every one of these files/folders mean. Here's what you need to know:
* The `dependencies/` folder is the directory sampctl puts all dependencies in. If you, for example, want to use the streamer, you simply let sampctl handle it for you by passing the command `sampctl package install samp-incognito/samp-streamer-plugin:v2.9.4` into the command line.