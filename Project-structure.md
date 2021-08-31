## TL;DR

You will miss out some of the thinking behind the explained decision.
Yet you should be able to changing the project structure with just reading the code snippets.
Please be aware, that `To` marks the Symfony default and `From` shows the changes.
If you wanna reverse to the Symfony defaults, because you disagree with everything explained here, you just read from button to top.

## What do you mean?

Trigger warning, this topic could seem like a opinionated debate.
Hopefully all points explained in this entry will leave you with an better understanding of a real problem.
For all Symfonycast tutorials you will find the default Symfony structure.
This makes learning easier, because most projects use this default and
it makes features like `Symfony Flex` possible.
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

## What Symfony defaults really are

They are the minimal, most generic solution to organise a project.
This is needed for a framework as big as Symfony. 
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
2. When the directories are configurable, we gain flexibility and a developer can mold the tools to his/her **understanding**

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
Everything you need to change will be explained down here, 
but you should also be able to transform DataWiz to the defaults,
when you reverse the provided instructions.

### Changing `src` into `source`

This requires a little more understanding than Symfonycast provides.
The `src` abbreviation is common in programming and by no means false.
Yet, it is inconsistent to the rest of the directories and easy to change.
Everywhere we reference `src`, we need to reference `source` instead.
This step could be scripted, but we learn more by showing everything.

#### `composer.json`

Composer needs to now, where our codebase lives to enable autoloading with the Symfony specific App\ prefix.
This is the first and last time we touch the `composer.json` file. 
PhpStorm uses this information to predict the desired namespace for new files, so tooling will also work.

```json
// From
    "autoload": {
        "psr-4": {
            "App\\": "src/"
        }
    },
// To
    "autoload": {
        "psr-4": {
            "App\\": "source/"
        }
    },
```

#### `config/services.yaml`

This is the core of Symfony. 
Those lines control where dependencies are injected and you could even configure how.
The example stripped the comments and changes just the `source` part.

```yaml
# From
    App\:
        resource: '../src/*'
        exclude: '../src/{DependencyInjection,Entity,Migrations,Tests,Kernel.php}'

    App\Controller\:
        resource: '../src/Controller'
        tags: ['controller.service_arguments']

# To
    App\:
        resource: '../source/*'
        exclude: '../source/{DependencyInjection,Entity,Migrations,Tests,Kernel.php}'

    App\Controller\:
        resource: '../source/Controller'
        tags: ['controller.service_arguments']
```

#### `config/routes/annotations.yaml`

If you start the application now, no annotations will work.
Per default not all files are scanned for annotations, so let's tell Symfony about `source` again.
Please note the same filename exist in `config/packages/` and has a different purpose.
This `config/packages/annotations.yaml` is irrelevant for the project structure.

```yaml
# From
controllers:
    resource: ../../src/Controller/
    type: annotation

kernel:
    resource: ../../src/Kernel.php
    type: annotation

# To
controllers:
    resource: ../../source/Controller/
    type: annotation

kernel:
    resource: ../../source/Kernel.php
    type: annotation
```

#### `config/packages/doctrine.yaml`

This file will only exist if you have the `doctrine-bundle` installed.
It defines where doctrine will load entities from.
While we are at it, we can rename this file into `config/packages/orm.yaml`.
This has no effect on how the file is evaluated, 
but improves the overview in the config folder a little bit.
Most of all it makes auto-completion in your shell easier.

```yaml
# From
    orm:
        auto_generate_proxy_classes: true
        naming_strategy: doctrine.orm.naming_strategy.underscore_number_aware
        auto_mapping: true
        mappings:
            App:
                is_bundle: false
                type: annotation
                dir: '%kernel.project_dir%/src/Entity'
                prefix: 'App\Entity'
                alias: App
# To
    orm:
        auto_generate_proxy_classes: true
        naming_strategy: doctrine.orm.naming_strategy.underscore_number_aware
        auto_mapping: true
        mappings:
            App:
                is_bundle: false
                type: annotation
                dir: '%kernel.project_dir%/source/Entity'
                prefix: 'App\Entity'
                alias: App
```

#### `config/packages/doctrine_migrations.yaml`

This file contains where to put migrations and could be changed to conform with our renaming.
But to solve the migration problem, we need to delete this file.
No worry, migrations will be configured at the end.

```yaml
doctrine_migrations:
    dir_name: '%kernel.project_dir%/src/Migrations' # here would be the change
    namespace: DoctrineMigrations # This will be solved differently as well
```

At this point, the application should work with `source` as the root of the codebase.
Next up is how we bring controller, templates and assets together.

### Uniting `Controllers/`, `templates/` and `assets/` under `View/`

DataWiz has as any Symfony application two main concerns.
It solves a problem within a certain domain and it presents this solution to a user.
All the structure to do this work is following the Model-View-Controller pattern.
So the default structure is pretty close to generic names to describe the components of this pattern.
Again, there is nothing wrong with that, but it could be made easier.
If we group related files under their tasks, we can identify two types of files.
First is a set of domain related files. 
Those will be explained below later.
Second is the view of the user and everything we need to manage this view.
This will be our topic for this section.
What does a developer need to provide a view to something in DataWiz?
He will need a controller, this controller will render a template and this template will be related to assets.
So if a developer changes anything related to the view of DataWiz, he will work with those three type of files.
The default structure makes traversing between those relationships harder than it needs to be.
The `templates` directory and the `assets` directory are in the project root, while Controllers are in `source/Controllers` for us.
Why do we have a `source` directory, but still have code outside of it?
Those three parts will be one working unit of our application and could therefore be placed together for better understanding.
So if a new developer looks at the codebase he find everything related to change the view of DataWiz in a folder called `View`.

#### Moving `source/Controllers` to `source/View/Controllers`

We saw every file of this change before.
Because changing `src` into `source` was also like moving all controllers into a new directory.

###### `config/services.yaml`
```yaml
# From
    App\:
        resource: '../source/*'
        exclude: '../source/{DependencyInjection,Entity,Migrations,Tests,Kernel.php}'

    App\Controller\:
        resource: '../source/Controller'
        tags: ['controller.service_arguments']

# To
    App\:
        resource: '../source/*'
        exclude: '../source/{DependencyInjection,Entity,Migrations,Tests,Kernel.php}'

    App\View\Controller\:
        resource: '../source/View/Controller'
        tags: ['controller.service_arguments']
```

###### `config/routes/annotations.yaml`

```yaml
# From
controllers:
    resource: ../../source/Controller/
    type: annotation

kernel:
    resource: ../../source/Kernel.php
    type: annotation

# To
controllers:
    resource: ../../source/View/Controller/
    type: annotation

kernel:
    resource: ../../source/Kernel.php
    type: annotation

```

#### Moving the templates directory

You just change the config for the templates. 

```yaml
# To
twig:
    default_path: '%kernel.project_dir%/source/View/Templates'
    debug: '%kernel.debug%'
    strict_variables: '%kernel.debug%'
    exception_controller: null
```

#### Moving the assets directory

This is not Symfony's business and is done only in your `webpack.config.js`.

```js
// TO
.addEntry("app", "./source/View/Assets/Scripts/app.js")
.addEntry("codebook", "./source/View/Assets/Scripts/app-codebook.js")
```

### Where are my config files?

All configuration specific for a tool was moved to `.tools/config`.
To make the current configuration work with default commands for `webpack`, `php-unit`, `php-cs-fixer` and `tailwind` just link those files (i would call it clutter) into the project root. The `makefile` already uses the right parameters to work seamlessly with this configuration.

#### Why have you moved all configuration like this?

This would enable a organisation wide configuration of the most important tools for our software stack. It's just a proof of concept for now, so feel free to revert it if you love a cluttered project root.