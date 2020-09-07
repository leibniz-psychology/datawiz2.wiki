# The idea

Projects get complex pretty fast and with more complexity, grows the number of commands one developer or operator needs to interact with the codebase. This can become a obstacle for everyone within the team, because you could forget a command, you could missuse a command or you don't even now how to start. The best solution we came across until now was presented at symfony live 2018 by Roman Gautier. His proposal is a makefile which documents all the commands and runs them only if needed. This creates a versioned interface for developer within the project and the following paragraphs explain, how you use the interface created for datawiz.

## Makefile structure

### Variable section

At the top of the file you find all variables defaults. If you create a file called `makevars` you can set your own values for those.

### Interface section

In the middle part you find all make targets that are intended for a developer to use in everyday work. Those targets are all `PHONY` which means in makefile language that you can run them, even if a file with their name exists.

### Helper target section

Most targets in the interface section can't solve a problem without help. Everything needed to accomplish what the interface defines, will find it's place at the button of the makefile. No target here is `PHONY`, because most of them should rerun if a change in a file occur or should only run if a file needs to be created. 