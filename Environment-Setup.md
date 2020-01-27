This page gives a quick introduction on how to get your development environment set up using sampctl and how to structure your project folders and files. Don't worry, we'll go step by step.

## Workspace

If you don't already have a dedicated workspace for your Pawn/SA:MP/open.mp-related projects, I strongly suggest you make one. It's common practice anyway and keeps everything clean and organized. For example, you could create a directory `C:/Users/<username>/PawnProjects`. Inside your workspace directory, create a new folder for your new project, like `my-awesome-gamemode`.

Now, open your Visual Studio Code Editor and open your project folder such that it appears on the left-hand side. Right now, there is nothing in there, but that's going to change soon enough.

## Initializing a Package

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

```
<project-folder>/
├── .vscode/
├── utils/
├── .gitattributes
├── .gitignore
├── pawn.json
└── README.md
```

You don't need to care too much about what each and every one of these files/folders mean. Here's what you need to know:

The `dependencies/` folder is the directory sampctl puts all dependencies in. If you, for example, want to use the streamer, you simply let sampctl handle it for you by passing the command `sampctl package install samp-incognito/samp-streamer-plugin:v2.9.4` into the command line.

The [`pawn.json`](https://github.com/Southclaws/sampctl/wiki/Package-Definition-Reference) contains an array of configuration settings. It looks something like this:

```
{
  "user": "<your-github-username>",
  "repo": "<project-name>",
  "entry": "main.pwn",
  "output": "main.amx",
  "dependencies": ["sampctl/samp-stdlib"]
}
```

We'll get back to the `pawn.json` in the next chapter.

## Entry Script

You might remember when we initialized our package, sampctl asked us to enter a script name at the very end. By default, it's `test.pwn` but we gave it the name `main.pwn`. This is your entry script. Now, what is an entry script you might ask.

In order to understand why we need an entry script, it's important to understand that standalone libraries, or "includes", cannot be compiled on their own. They need to be embedded into a script that can actually be run, or to be more precise, a script that contains the main game loop `main() {}`.

So, an entry script is the script that contains the main game loop and includes all of the modules in one place so they can be compiled together. A bare-bones entry script looks like this:

```pawn
#include <a_samp> // Includes all of SA:MP's natives.

main() {} // The main game loop that makes the server a runnable program.
```

Create a `main.pwn` in the root directory of your project with the contents above and you're ready to move on.

## Folder Structure

Now, let's explore how you should organize your project folders and files. Go ahead and create the following folder structure:

```
<project-folder>
├── .vscode/
├── config/
├── dependencies/
├── filterscripts/
├── gamemodes/
├── libs/
├── modules/
├── plugins/
├── scriptfiles/
└── utils/
```

* `config/` contains global definitions/constants to be used gamemode-wide, i.e. a list of colors with their respective color codes inside of a `colors.pwn` or cardinal directions inside of a `cardinal_dir.pwn`.
* `dependencies/` contains dependency folders which are managed by sampctl. Do not touch anything in here.
* `filterscripts/` contains filterscripts. Check out the [sampctl documentation](https://github.com/Southclaws/sampctl/wiki/Filterscripts) on how to add filterscripts to your gamemode.
* `gamemodes/` contains the entry script of your gamemode.
* `libs/` contains all non-sampctl ("legacy") libraries.
* `modules/` contains all modules of the gamemode.
* `plugins/` contains all non-sampctl plugins.
* `scriptfiles/` contains files specifically required by non-sampctl plugins.
* `utils/` contains utility/helper functions as well as hooked functions, i.e. a `strings.pwn` for common string manipulation or a `hooks.pwn` with a hooked SetPlayerHealth native.

**Don't forget to move your existing `main.pwn` entry script into the `gamemodes` folder where it belongs!**

This change also needs to be reflected in the `pawn.json`. Open it and change the value (right side) of the `"entry"` field to `"gamemodes/main.pwn"` and the value of the `"output"` field to `"gamemodes/main.amx"`.

## Inclusion Order

Now that we've established a folder structure and determined where certain files belong, we need to take a closer look at the order in which all of these `.pwn` files are included such that...

1. the compiler doesn't need to reparse for functions used ahead of declaration and
2. modules can be included in _any_ order.

The following script is how your entry script should look like. The commented lines dictate the inclusion order. The actual inclusions below are just there for demonstration purposes.

```pawn
#include <a_samp> // Includes all of SA-MP's natives.

// Configuration
#include "../config/const.pwn" // Contains your gamemode-specific definitions, like colors, cardinal directions, etc.

// Utilities
#include "../utils/hooks.pwn" // Contains functions hooks.
#include "../utils/util.pwn" // Contains utility and helper functions.

// Dependencies
#include <YSI_Coding\y_hooks> // Must be included in the entry script and in EVERY single module that uses hooks.

// Custom libraries
#include "../libs/customlib.inc" // Contains all non-sampctl libraries.

// Modules
#include "../modules/<module>.pwn" // Contains data and implementation logic of module.

main() {} // Ensures we can actually run our script.
```