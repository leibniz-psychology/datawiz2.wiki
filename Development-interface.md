## The idea
Projects get complex pretty fast and with more complexity, grows the number of commands one developer or operator needs to interact with the codebase. This can become an obstacle for everyone within the team, because you could forget a command, you could misuse a command or you don't even now how to start. The best solution we came across until now was presented at Symfony live 2018 by Roman Gautier. His proposal is a makefile which documents all the commands and runs them only if needed. This creates a versioned interface for developer within the project and the following paragraphs explain, how you use the interface created for DataWiz.

## Makefile structure

### Variable section
At the top of the file you find all variables defaults. You can call make with your own values for every variable defined with `?=` like you would with every shell command.

### Interface section
In the middle part you find all make targets that are intended for a developer to use in everyday work. Those targets are all `PHONY` which means in makefile language that you can run them, even if a file with their name exists.

### Helper target section
Most targets in the interface section can't solve a problem without help. Everything needed to be accomplish what the interface defines, will find its place at the button of the makefile. No target here is `PHONY`, because most of them should rerun if a change in a file occurs or should only run if a file needs to be created. 

## The Development interface

#### Help
If you just type `make` without anything else, you get the default target of a makefile. For DataWiz this is set to `help` and will print out all targets (and short explanations) which are relevant for the work of a new developer or an operator. A closer look within the `makefile` reveals some pretty magical `awk` usage. No worries, you never have to change that and the author of the `makefile` didn't invented it. This one-liner enables a coloured output and was part of the Symfony live slides mention at the beginning.

### General

#### Install
Will install dependencies from `npm` and `composer`. It will also run webpack to create the assets needed.

#### Run
If no Symfony CLI server is running, it will be started. It will also start a watcher to recompile CSS changes and then goes in the background to let you work.

#### Stop
This stops the development server created with `make run`.

#### Status
This will print if the development server and the attached tasks like webpack watchers are running.

#### Logs
Shortcut to look at the logs of the current environment.

#### Clean
You maybe encounter an error that should not happen, you maybe change the `make install` command and want to see if you broke something. For this case you need to remove everything done by the previous commands and go back to the files which should be into source control. With this target you accomplish exactly that.

### Code Quality

#### Tests
The simplest target yet. It just runs `phpunit` for you and it has the position of the config file, so your first level in the project is tidy and your test command is short. This target will most likely be split in the future to accomplish a more granular call of test cases.

#### Codestyle
This target will run php-cs-fixer, prettier and stylelint to correct any style fauxpax you maybe make. Prettier has no config, stylelint config is part of the `package.json` and the php-cs-fixer config is currently in `.tools/config`.

### Symfony

#### Assets
Here comes the secret of a `makefile`. You can have a target be dependent of another target and in the background, both the run and this target have the same execution. In both cases it will execute `webpack encore` to build the static assets.

#### Database
If no database for the current environment exists, create one and apply the current ORM mapping as a schema.

#### Diff
In production our data needs to be preserved between database changes. You gonna create a Symfony migration with this command for that purpose.

#### Migrate
A migration **ALWAYS** needs to be modified before you can apply it to production. A default migration just drops and recreates columns. This is a nightmare for production. If you double-checked the migration to work without data-loss, you can apply the migration with this command.

#### Fixtures
To actually manually test the application in a reproducible way you will need data in your application. Fixtures are dummy data entries to easily get your application working. This command applies the fixtures for DataWiz.

#### Assets
This simply runs webpack for you.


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