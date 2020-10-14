## What do you mean?

Trigger warning, this topic could seem like a opinionated debate.
Hopefully all points explained in this entry will leave you with an better understanding of a real problem.
For all Symfonycast tutorials you will find the default Symfony structure.
This makes learning easier, because most projects use this default and
it makes features like `symfony flex` possible.
The documentation promotes it as a best practice and explicitly tells you
_unless your project follows a development practice that imposes a certain directory structure, 
follow the default Symfony directory structure_.
The default looks like this:

```
├─ assets/
├─ bin/
├─ config/
│  ├─ packages/
│  └─ services.yaml
├─ migrations/
├─ public/
│  ├─ build/
│  └─ index.php
├─ src/
│  ├─ Kernel.php
│  ├─ Controller/
│  ├─ DataFixtures/
│  ├─ Entity/
│  ├─ Repository/
│  └─ Security/
├─ templates/
├─ tests/
├─ translations/
├─ var/
└─ vendor/
```

This advice is the complete opposite of the Symfonycast explanations.
After every command, the instructor is proud to tell you, those files are still your files.
You are free to change them and structure them as you like, without Symfony standing in your way.

## What symfony defaults really are

They are the minimal, most generic solution to organise a project.
This is needed for a framework as big as symfony. 
Let us think through the idea of a framework for a moment.
A framework provides the functionality for more specific tasks than the language itself.
In difference to a library, a framework will also provide a complete application flow and 
will only ask for your logic, when needed. 
So Symfony comes with everything to run an web application, but this application would have no content.
We provide only what leads to content and what we need to implement custom logic connected to this content.
If the framework relies on calling our files, somehow must be detected which files provide which information.
Now as framework inventor, we face a tradeoff.
Should we require files in a certain order or should it be configurable where the files are?

1. When the directories are fixed, we gain easy documentation and we can **setup everything with scaffolding**.
2. When the directories are configurable we gain flexibility and a developer can mold the tools to his/her **understanding**

Actually, Symfony is doing both of those options and hides number two for most users.
To enable easy tutorials and quick starts they adopted this default structure.

## Why then changing the project structure?

Changing the project structure relies on one big assumption:
_understanding the codebase later is the most important task to write code at all_.
Like Martin Fowler said: "Any fool can write code that a computer can understand. 
Good programmers write code that humans can understand."
This assumption is valid for almost all organisations, because we never know who will read our code later.
Using the default structure, we end up splitting feature between a number of folders.
There is no indication of boundaries from just viewing the files. 
A new developer would have to search for every file, thats part of a feature, to make a change.

If we have now multiple projects in our organisation, they all look the same in `src`, but they feature completely different logic.
Again, to create a better understanding of any feature provided by that project, we need to examine the files involved.
Without preparation, no one other than the author can tell apart which file has which dependencies and which features it will supply.

## What should we change?

Most useful is a project structure, if we can use it to navigate the codebase and maybe even judge a part of the code-quality.
Therefore it would be best to require a structure, which encourages good design and makes bad design harder to do.
A custom structure should also solve other problems we encouter, while developing with Symfony like the [migrations](https://github.com/leibniz-psychology/datawiz2/wiki/How-to-migrate) problem.
Those principles lead to the following proposal of changes:

- Clear the name inconsistency of `src`. We will change it to `source` for clarity
- Put stuff that changes together in the same directory
  - Keep `webpack encore assets`, `templates` and `controller` together as `view`.
  - Keep `entities`, their `repositories`, `migrations` and `fixtures` together as the `domain` of the application
  - Move all specific configuration files in their respective directory. So no `webpack.config.json` in our project root
- Solve the [migration](https://github.com/leibniz-psychology/datawiz2/wiki/How-to-migrate) problem by defining different directories per `environment`
- Setup a new directory for every feature of the application and group features, if they are strongly related.

This proposal applied would look like this:
```
├─ bin/
├─ config/
├─ public/
├─ source/
│  ├─ Kernel.php
│  ├─ Domain/
│  │   ├─ Model/
│  │   ├─ Access/
│  │   └─ State/
│  │       ├─ Fixtures/
│  │       └─ Migrations/
│  │           ├─ Development/
│  │           ├─ Test/
│  │           └─ Production/
│  ├─ View/
│  │   ├─ Controller/
│  │   ├─ Templates/
│  │   └─ Assets/
│  ├─ Feature1/
│  ├─ Feature2/
│  └─ Security/
│      ├─ Authentication
│      └─ Authorization
├─ tests/
├─ translations/
├─ var/
└─ vendor/
```

## How to transform a project?

If you wanna use this concept for other projects, it will certainly help to have guidance.
Everything you need to change will be explain down here, 
but you should also be able to transform DataWiz to the defaults,
when you reverse the provided instructions.

### Changing `src` into `source`

This requires a little more understanding than symfonycast provides.
The `src` abbreviation is common in programming and by no means false.
Yet, it is inconsistent to the rest of the directories and easy to change.
Everywhere we reference `src`, we need to reference `source` instead.
This step could be scripted, but we learn more by showing everything.

#### composer.json

From
```json
    "autoload": {
        "psr-4": {
            "App\\": "src/"
        }
    },
```

To
```json
    "autoload": {
        "psr-4": {
            "App\\": "source/"
        }
    },
```