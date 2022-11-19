> The assets/code you can download on GitHub website does not include stripe´s PHP library on default (since it is a git submodule)! It is recommended to install this the Plug-In as a git submodule as well. That´s the reason why this repository is a template now since payment process may vary from project to project.

### Git Submodule (Recommended)
You can add the Kirby Memberkit Plug-In as a git submodule as well:
````bash
$ cd YOUR/PROJECT/ROOT
$ git submodule add https://github.com/kreativ-anders/kirby-memberkit.git site/plugins/kirby-memberkit
$ git submodule update --init --recursive
$ git commit -am "Add Kirby Memberkit"
````
Run these commands to update the Plug-In (and all other submodules):
> **main** not "master"!
````bash
$ cd YOUR/PROJECT/ROOT
$ git submodule foreach git checkout main
$ git submodule foreach git pull
$ git commit -am "Update submodules"
$ git submodule update --init --recursive
````
### Git Template
Use this repository as template and create your own version of it.