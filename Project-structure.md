## What do you mean?

Trigger warning, this topic could seem like a opinionated debate.
Hopefully all points explained down this entry will leave you with a objective understanding of a problem.
For all symfonycast tutorials you will find the default symfony structure.
This makes learning easier, because most projects use this default and
this default makes features like `symfony flex` possible.
The documentation promotes it as a best practice and explicitly tells you
_unless your project follows a development practice that imposes a certain directory structure, 
follow the default Symfony directory structure_.
The default looks like this:

```
├─ assets/
├─ bin/
│  └─ console
├─ config/
│  ├─ packages/
│  └─ services.yaml
├─ migrations/
├─ public/
│  ├─ build/
│  └─ index.php
├─ src/
│  ├─ Kernel.php
│  ├─ Command/
│  ├─ Controller/
│  ├─ DataFixtures/
│  ├─ Entity/
│  ├─ EventSubscriber/
│  ├─ Form/
│  ├─ Repository/
│  ├─ Security/
│  └─ Twig/
├─ templates/
├─ tests/
├─ translations/
├─ var/
│  ├─ cache/
│  └─ log/
└─ vendor/
```

This advice is the complete opposite of the symfonycast tutorial explanation.
After every command the instructor is proud to tell you, those files are still your files.
You are free to change them and structure them as you like, without symfony standing in your way.

## What symfony defaults really are

They are the minimal, most generic solution to organise a project.
This is needed for a framework as big as symfony. 
Let us think through the idea of a framework for a moment.
A framework provides the functionality for more specific tasks than the language itself.
In difference to a library, a framework will also provide a complete application flow and 
will only ask for your logic, when needed. 
So Symfony comes with everything to run a web-application, but this application would have no content.
We provide only what leads to content and what we need to implement custom logic.
If the framework relies on calling our files, somehow must be detected which files provide which content.
Now as framework inventor, we face a tradeoff.
Should i require files in a certain order or should it be configurable where the files are?

1. When the directories are fixed, we gain easy documentation and we can **setup everything with scaffolding**.
2. When the directories are configurable we gain flexibility and a developer can mold the tools to his/her **understanding**

Actually, Symfony is doing both of those options and hides number two for most users.
To enable easy tutorials, really quick starts and out of the box working applications they adopted this default structure.

## Why then changing the project structure?

Changing the project structure relies on one big assumption:
_understanding the codebase later is the most important task to write code at all_.
Like Martin Fowler said: "Any fool can write code that a computer can understand. 
Good programmers write code that humans can understand."
This assumption is valid for almost all organisations, because we never know who will read our code later.
Using the default structure, we end up having vastly different applications looking like the same folderwise.
There is no indication of boundaries from just viewing the files. 
A new developer would have to look into every file to grasp it's purpose.
But that is not enough, to really understand everything, you must also comprehend how the files interact and depend on one another.

If we have now multiple projects in our organisation, they all look the same in `src`, but they feature completely different logic.
Again, to create a better understanding of any feature provided by that project, we need to examine the files involved.
Without preparation, no one other than the author can tell apart which file has which dependencies and which features it will supply.
