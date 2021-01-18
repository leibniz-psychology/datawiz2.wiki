## The idea
Projects get complex pretty fast and with more complexity, grows the number of commands one developer or operator needs to interact with the codebase. This can become an obstacle for everyone within the team, because you could forget a command, you could misuse a command or you don't even now how to start. The best solution we came across until now was presented at Symfony live 2018 by Roman Gautier. His proposal is a makefile which documents all the commands and runs them only if needed. This creates a versioned interface for developer within the project and the following paragraphs explain, how you use the interface created for DataWiz.

## Makefile structure

### Variable section
At the top of the file you find all variables defaults. If you create a file called `makevars` you can set your own values for those.

### Interface section
In the middle part you find all make targets that are intended for a developer to use in everyday work. Those targets are all `PHONY` which means in makefile language that you can run them, even if a file with their name exists.

### Helper target section
Most targets in the interface section can't solve a problem without help. Everything needed to accomplish what the interface defines, will find its place at the button of the makefile. No target here is `PHONY`, because most of them should rerun if a change in a file occur or should only run if a file needs to be created. 

## The Development interface

#### Help
If you just type `make` without anything else additionally, you get the default target of a makefile. For DataWiz this is set to `help` and will print out all targets which are relevant for the work of a new developer or an operator. A closer look within the `makefile` reveals some pretty magical `awk` usage. No worries, you never have to change that and the author of the `makefile` didn't invented it. This one-liner enable a coloured output and was part of the Symfony live slides mention at the beginning. It was slightly modified to allow parsing of all included makefile (MAKELIST contains all files included).

### Debug
Print parts of the current config


### General

#### Install
After the project is cloned from Github, every developer needs to install all dependencies listed in the `package.json` and the `composer.json`. But DataWiz requires even more setup to really get started. You also need a sqlite database as mockup for the real database and maybe some folders that will get content with your development. This is a necessary action, because we would blow up our repository with migrations of every developer and every idea they had, if we commit them to Github. This target is maybe doing even more work for you, like inserting a schema and applying fixtures. No matter what it does, everything you need to get a runnable DataWiz for your local development machine will be included. This way you are ready to code after one command.

#### Run
A typical Symfony application has many tasks before a change is actually visible. If you change a Entity, you will need a migration. If you wanna have fixtures (and we absolutely want them) you need to reapply your fixtures and maybe even change the schema. All this should run in order and before you start your development server. With this target you need only one command to run everything, even the steps i didn't mentioned here. You don't even need to worry about performance, under the hood everything that was applied is marked and `make` is smart enough to run a command only if changes occurred.

#### TBA: watch
UX design profits greatly from fast feedback loops. Rerunning commands however are not very compatible with `make`. Thats why the run target was introduced instead of a watch command. After some research, we discovered the `symfony cli` is able to manage way more than a simple SSL encrypted server. You can register other commands/daemons and everythin will run in the background. This means a `make watch` is possible and a implementation will follow

#### Clean
You maybe encounter an error that should not happen, you maybe change the `make install` command and wanna see if you broke something. For this case you need to remove everything done by the previous commands and go back to the files which should be into source control. With this target you accomplish exactly that.

### Symfony

#### Assets
Here comes the secret of a `makefile`. You can have a target be dependent of another target and in the background, both the run and this target have the same execution. In both cases it will execute `webpack encore` to build the static assets.

#### Migrations
The same concept applies to this target. Only how `make` identifies if something changed will be different from the previous target.

#### Fixtures
This is essentially the same as the asset and migration target and needs no more explanation.

### Quality

#### Tests
The simplest target yet. It just runs `phpunit` for you and it has the position of the config file, so your first level in the project is tidy and your test command is short. This target will most likely be split in the future to accomplish a more granular call of test cases.

#### Codestyle
This target will run php-cs-fixer, prettier and stylelint to correct any style fauxpax you maybe make. Prettier has no config, stylelint config is part of the `package.json` and the php-cs-fixer config is currently in `.tools/config`.

#### Analysis
A static analyzer can help finding semantic errors before you run the code. Thats why we included `psalm` from vimeo as static analyzer. The analyzer is fast enough for the current codebase and should run as part of our githooks.

#### Hooks
Githooks are genius and awful at the same time. For some reason, they are not commited into vcs by default and personally i don't wanna try out how git reacts to parts of the `.git` directory in vcs. Thats why this tasks was created. Every hook in `.tools/hooks` will be symlinked to `.git/hooks`. This allows all tooling to be in a central place. Further we could create a whole hooks library as long as they are self contained within the project. The hooks should run quality assurance tasks like a formatter and a static analyzer.

#### TBA: default_path
Sometimes you wish your commands could all be precise one word commands and then reality hits you like a rock. This target could unfortenately not be named much better and will symlink all tool configuration back to their default location. This is a proposed workaround for any contributor that uses tools that rely on the default path of lets say `webpack.config.json`. 

### Deployment

#### Deploy
This simply runs the playbook in `infrastructure/` and uses your predefined inventory to choose the machine. Per default your inventory should be named after your choosen environment and your playbook

## Caveats modifying the 'makefile'

### Pipes
If you wanna pipe `stout` and `sterr` away to maintain a clearer output of your targets, you will most likely use `&>`. This however can lead to problems, if the shell `make` runs your commands in an shell which uses strict POSIX syntax. Your `bash` compliant pipe will result in background tasks (caused by the `&`) and it will be a mess.  To prevent such issues, please use `command > /dev/null 2>&1`.

```shell
# Example:
# Prevent this:
npm install &> /dev/null # messy output, out of executionorder
# Do that:
npm install > /dev/null 2>&1 # execute npm install without any output
```

### 'Makerecipe' sequence

If you start to integrate your own makerecipes, please notice that there is no native support for the whole idea within make.
A 'makerecipe' is basically just another makefile which gets included into your running one.
This means `make` stops parsing the given makefile and  jumps to the included one.
Because of this, it is crucial for all includes to run after their depended variable definition or target definitions.
You should always create a 'makerecipe' as self-contained box of rules.
Only the 'main' makefile should call target out of a recipe.
Go against this advise at your own peril.