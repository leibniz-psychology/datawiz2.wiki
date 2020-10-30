Hello and nice to write for you. 
This wiki is intended to give you more information about the DataWiz codebase.
All critical inventions made between january 2020 and december 2021 will be gathered here.
The purpose of everything you read here, is to guide your understanding of why the code looks a certain way.
It is a more explizit way of retaining the thinking behind everything this repository contains.
Scroll down to find our most frequently asked questions.
Of course, no documentation is perfect and there will be outdated information here at some point in time.
If you find any mistakes, please open an issue.

## Authors [DataWiz](https://datawiz.netlify.app) 2

### Code
- Michael Cremer
- Florian Grässle

### Domain knowledge
- Katarina Blask
- Michael Bosnjak
- Erich Weichselgartner

## Authors [DataWiz](https://github.com/ZPID/DataWiz) 1

### Code
- Ronny Bölter

### Domain knowledge
- Ina Dehnhardt
- Martin Kerwer
- Erich Weichselgartner

# F.A.Q.

### The dependencies of DataWiz are broken?

There is more than one reason for your current working directory state to stop working.
Please note, that after some commits your temporary data in `var/` becomes incompatible.
So even with automated workflows, you might need to run `make clear` and `make install` again.

### Why does `npm` freezes when using `make install`?

This is unfortenately an unsolved problem with NodeJS 15.
If you use `npm` in version 7.0.1 you end up with a freezed installation.
Please use NodeJS 14 like stated in the Readme.

### I got an audit alert from `npm audit`, what should i do?

Please open an issue or submit a pull request, if you are able to solve the issue.
Thank you for keeping our project secure.