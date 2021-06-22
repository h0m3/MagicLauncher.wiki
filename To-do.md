This is a list of stuff to do in the project

# Add support for more platforms

The objective is to have a comprehensive list of platforms supported to launch, its impossible to implement all platforms available but I want to implement the most used ones.

The follow platforms are planned to have some sort of support:

- EA Origin
- Microsoft Store
- Xbox / Game Pass
- Blizzard Battle.net
- Bethesda Launcher
- Rockstar Social Club
- Oculus Launcher

## Single executable

Today I build two versions, one "debug" that shows the console and output and one "release" that doesn't open anything, debug included. I'm planning to add a instruction to include both versions into a single one with a flag to show the terminal and debug it or even show only text if its running over a terminal.

# Custom Launcher

Add support for any launcher with a custom key, so you can implement some functionalities to any launcher you'd like, not only supported ones.

# Application startup and Monitoring

Today, I check for a process of the application / game to see if its running, using a explicit process name and timeout. Its cumbersome to the user, one idea is to automatically detect that information, that's probably will be done in a launcher by launcher basis.

# Launcher path

The launcher path is used for some launchers (today only Steam) to launch applications, that is done because i couldn't done some actions using URLs, but the best way to do it today in a portable fashion is to use URLs because they aren't dependent on the launcher path. Today I do calculate path based on the default path and `%PROGRAMFILES%` variable from the OS, its not the best way. Even getting the path of the launcher automatically is better than the current way of doing. Because on a custom install you have to supply the path of the launcher manually.

On some launchers there's no need for the launcher path like Epic and Ubisoft.

# Killing platform

A feature of **MagicLauncher** is the ability to optionally close the platform when the game ends, that concept is useful for some platforms that detect that a game is running by checking for its sub-processes, Steam does like that, so closing the platform make sure that your status is correctly updated.

The problem in that approach is that you don't have a good documentation for the platforms in question, specially laucnher options, so closing the platform the correct way is hard. Today I'm able to do it correctly on Steam because of it awesome documentation. But today an alternative way I do is to wait for a timeout, that is necessary to avoid corrupting any cloud sync done after the game closes and then killing the platform process, its not a elegant solution and I'm planing to add a better way to do it.

Another point is that today auto closing the platform is handled by a autoclose variable set manually, but the best approach is to close the platform only if was open by **MagicLauncher** and leave it open otherwise, the autoclose variable can keep existing to disable closing the platform definitively.

# Process handling

Today I rely on internal golang forking and process subroutines on [exec](https://golang.org/pkg/os/exec/) and [os](https://golang.org/pkg/os/) modules and also the [go-ps](https://pkg.go.dev/github.com/mitchellh/go-ps) library but the idea is to take better control over the process execution.

# Timer

Today the platform rely heavily in the [time](https://golang.org/pkg/time/) library to wait, remaining idle but that's not a good solution. The idea is to lower the dependency on sleeps and the time library itself.

# MagicConverter

The user still need to get all the information and build the JSON manually, something that its not ideal, so one of my objectives is to read the link (url file) created by the launcher and convert it automatically into a JSON for **MagicLauncher** in a tool or even read automatically all games from a given platform.

Currently I don't see a way to check the running processes of a game, but something can be done in the future for that.

# Documentation

Well, this point is just to keep improving the documentation and code commenting, since improvement is always possible and welcome.

# MacOS and Linux launchers

That is a complicated topic, today the launcher is mainly focused on Windows, there's a couple of reasons. The biggest roadblock to making a MacOS version is that I don't own any Apple hardware, so its pretty hard to implement a working version for MacOS or any Apple device.

And the reason for no Linux version is pretty simple, actually i do like Linux a lot, most of the code is actually built and compiled on Linux for Windows. The only reason that's there's no Linux version is that currently this tool is pointless for Linux. Today the only platform that supports Linux natively is Steam, most other games are just standalone executable, so there's really no need for a multi-platform launcher on Linux since there's only one platform. But I plan to make it Linux ready since this status may change in the future.

# Convert this page into issues

The ideal way of doing this is to convert this page into issues of the project.

# Installer

Add support for a Windows installer package