# Why using the Windows Subsystem for Linux?

DataWiz as application is heavily dependent on unix tools.
This is based on the background of the maintainers of this current itereation of the project.
Maybe you will be a future maintainer or you wanna contribute in some way and doesn't have the experience with those tools.
In that case, it is likely that you don't run a Linux or MacOS system, but
without tools like `make` or `awk`, you can't run the intended development process.
This would mean additional work for new developer on Windows and can be prevented.
Microsoft has admitted, that the unix toolchain works much better with running real unix and provides a features implementing exactly that.
So to get DataWiz running on a Windows system you need to run it within the Windows Subsystem for Linux.
How to run DataWiz there and what you need to pay attention to, will be described on this wiki entry.