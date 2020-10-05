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
If you just type `make` without anything else additionally, you get the default target of a makefile. For DataWiz this is set to `help` and will print out all targets which are relevant for the work of a new developer or an operator. A closer look within the `makefile` reveals some pretty magical `awk` usage. No worries, you never have to change that and the author of the `makefile` didn't invented it  or changed it either. This one-liner enable a coloured output and was part of the Symfony live slides mention at the beginning.

### General

#### Install
After the project is cloned from Github, every developer needs to install all dependencies listed in the `package.json` and the `composer.json`. But DataWiz requires even more setup to really get started. You also need a sqlite database as mockup for the real database and maybe some folders that will get content with your development. This is a necessary action, because we would blow up our repository with migrations of every developer and every idea they had, if we commit them to Github. This target is maybe doing even more work for you, like inserting a schema and applying fixtures. No matter what it does, everything you need to get a runnable DataWiz for your local development machine will be included. This way you are ready to hack after one command.

#### Run
A typical Symfony application has many tasks before a change is actually visible. If you change a Entity, you will need a migration. If you wanna have fixtures (and we absolutely want them) you need to reapply your fixtures and maybe even change them. All this should run in order and before you start your development server. With this target you need only one command to run everything, even the steps i didn't mentioned here. You don't even need to worry about performance, under the hood everything that was applied is marked and `make` is smart enough to run a command only if changes occurred.

#### Tests
The simplest target yet. It just runs `phpunit` for you and it has the position of the config file, so your first level in the project is tidy and your test command is short. This target will most likely be split in the future to accomplish a more granular call of test cases.

#### Clean
You maybe encounter an error that should not happen, you maybe change the `make install` command and wanna see if you broke something. For this case you need to remove everything done by the previous commands and go back to the files which should be into source control. With this target you accomplish exactly that.

### Symfony

#### Assets
Here comes the secret of a `makefile`. You can have a target be dependent of another target and in the background, both the run and this target have the same execution. In both cases it will execute `webpack encore` to build the static assets.

#### Migrations
The same concept applies to this target. Only how `make` identifies if something changed will be different from the previous target.

#### Fixtures
This is essentially the same as the asset and migration target and needs no more explanation.

### Deployment

#### Inventories
We decided to not commit any ip-addresses into version control, yet you need an inventory to run ansible. An inventory is just a list of machines to which you wanna apply your playbook to. For DataWiz we need multiple inventories. They are created for specific use cases such as a deployment to the zpid intern test server or to deploy to production. This target allows you to create your inventories out of values from your `makevars` file. This way no address is shared over Github and you can easily update those inventories with one configuration file only.

#### Deploy
This simply runs the playbook in `infrastructure/` and uses your predefined inventory to choose the machine. It also creates the inventories, if there are not found. 

## Caveats modifying the `makefile`

### Pipes
If you wanna pipe `stout` and `sterr` away to maintain a clearer output of your targets, you will most likely use `&>`. This however can lead to problems, if the shell `make` runs your commands in an shell which uses strict POSIX syntax. Your `bash` compliant pipe will result in background tasks (caused by the `&`) and it will be a mess.  To prevent such issues, please use `command > /dev/null 2>&1`.

```shell
# Example:
# Prevent this:
npm install &> /dev/null # messy output, out of executionorder
# Do that:
npm install > /dev/null 2>&1 # execute npm install without any output
```