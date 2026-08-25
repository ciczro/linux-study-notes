# Chapter 1 — Getting Started with the Basics

*Linux Basics for Hackers, 2nd Edition — personal notes, with my own terminal output*

## Finding yourself with `pwd`

`pwd` (**p**resent **w**orking **d**irectory) returns your current location within the directory structure.

```
$ pwd
/home/ferrvciopontes
```

`whoami` checks which user you're currently logged in as.

```
$ whoami
ferrvciopontes
```

## Changing directories with `cd`

`cd` (**c**hange **d**irectory) moves you between directories from the terminal.

```
$ cd /etc
```

Confirm the move with `pwd`:

```
$ cd /etc
$ pwd
/etc
```

To move **up** one level in the file structure, use `cd ..`:

```
$ cd ..
```

> In my case this moved me from `/etc` up to `/`, the filesystem root — not to be confused with `/root`, which is the *home directory of the root user*. 

You can move up as many levels as needed:

- `cd ..` → up one level
- `cd .. ..` → up two levels
- `cd .. .. ..` → up three levels, and so on

## Listing directory contents with `ls`

`ls` (**l**i**s**t) shows the contents of a directory (files and subdirectories).

```
$ ls
Desktop      Projects
Documents    Public
Downloads    Templates
Music        testandocmdcat
newdirectory Videos
Pictures     wazuh-agent_4.14.7-1_arm64.deb
```

You can also list the contents of any specific directory (not just the current one) by naming it after the command:

```
$ ls Videos
```

To see more detail — permissions, owner, size, and last modified date — add the `-l` (long) switch:

```
$ ls -l
total 7272
drwxr-xr-x 2 ferrvciopontes ferrvciopontes 4096 Aug 24 07:31 Desktop
drwxr-xr-x 2 ferrvciopontes ferrvciopontes 4096 Aug  6 01:54 Documents
drwxr-xr-x 2 ferrvciopontes ferrvciopontes 4096 Aug 16 22:41 Downloads
drwxr-xr-x 2 ferrvciopontes ferrvciopontes 4096 Aug  6 01:54 Music
drwxrwxr-x 2 ferrvciopontes ferrvciopontes 4096 Aug 23 20:31 newdirectory
drwxr-xr-x 2 ferrvciopontes ferrvciopontes 4096 Aug  6 01:54 Pictures
drwxr-xr-x 2 ferrvciopontes ferrvciopontes 4096 Aug  6 01:54 Projects
drwxr-xr-x 2 ferrvciopontes ferrvciopontes 4096 Aug  6 01:54 Public
drwxr-xr-x 2 ferrvciopontes ferrvciopontes 4096 Aug  6 01:54 Templates
-rw-rw-r-- 1 ferrvciopontes ferrvciopontes   93 Aug 23 20:26 testandocmdcat
```

Some files in Linux are hidden and won't show up with plain `ls` or `ls -l`. To reveal hidden files, add the `-a` switch:

```
$ ls -la
total 7668
drwx------ 20 ferrvciopontes ferrvciopontes 4096 Aug 24 10:54 .
drwxr-xr-x  3 root           root           4096 Aug  6 01:50 ..
-rw-r--r--  1 ferrvciopontes ferrvciopontes  220 Aug  6 01:50 .bash_logout
-rw-r--r--  1 ferrvciopontes ferrvciopontes 5578 Aug  6 01:50 .bashrc
-rw-r--r--  1 ferrvciopontes ferrvciopontes 3526 Aug  6 01:50 .bashrc.original
drwxrwxr-x 13 ferrvciopontes ferrvciopontes 4096 Aug 24 10:39 .cache
drwxr-xr-x 15 ferrvciopontes ferrvciopontes 4096 Aug 15 09:30 .config
drwxr-xr-x  2 ferrvciopontes ferrvciopontes 4096 Aug 24 07:31 Desktop
-rw-r--r--  1 ferrvciopontes ferrvciopontes   35 Aug  6 01:54 .dmrc
drwxr-xr-x  2 ferrvciopontes ferrvciopontes 4096 Aug  6 01:54 Documents
...
```

## Getting help

Nearly every command, application, or utility has a dedicated help file.

```
$ nmap --help
Nmap 7.99 ( https://nmap.org )
Usage: nmap [Scan Type(s)] [Options] {target specification}
TARGET SPECIFICATION:
  Can pass hostnames, IP addresses, networks, etc.
  ...
```

You can also use `-h` or `-?` to reach the same help file — same result for `nmap`:

```
$ nmap -h
```

> **Convention:** Linux uses a double dash (`--`) before full-word options (e.g. `--help`) and a single dash (`-`) before single-letter options (e.g. `-h`). Not every application supports all three variants — if one doesn't work, try another.

## Referencing manual pages with `man`

Most commands and applications have a manual (`man`) page with a fuller description and synopsis.

```
$ man cat
CAT(1)                    User Commands                    CAT(1)
NAME
     cat - concatenate files and print on the standard output
SYNOPSIS
     cat [OPTION]... [FILE]...
```

## Searching with `locate`

`locate` is probably the easiest search command: followed by a keyword, it searches your entire filesystem for every occurrence of that word.

```
$ locate wallpaper
/etc/alternatives/desktop-plasma5-wallpaper
/home/ferrvciopontes/.mozilla/firefox/uotuv48a.default-esr/wallpaper
/home/ferrvciopontes/.mozilla/firefox/uotuv48a.default-esr/storage/default/https+++wallpapercave.com
...
```

> **Note:** results from `locate` can get overwhelming fast — my Firefox profile alone returned a dozen matches for one keyword.

## Finding binaries with `whereis`

`whereis` locates a binary file and also returns its source and man page location, if available.

```
$ whereis <binary_name>
```

## Powerful searches with `find`

`find` is the most powerful and flexible search utility. It can search any directory for a range of parameters: filename, creation/modification date, owner, group, permissions, and size.

```
$ find $HOME -name *.deb
/home/ferrvciopontes/wazuh-agent_4.14.7-1_arm64.deb
```

## Filtering with `grep`

`grep` filters output for a particular keyword — very useful piped after other commands to narrow down results.

## Creating files

Two simple ways to create a file:

**`cat`** (short for *concatenate*) is normally used to display file contents, but can also create small files using redirection:

```
$ cat > hackingskills
Hacking is the most valuable skill set of the 21st century.
```

Pressing Enter puts the terminal into interactive mode, waiting for input. Exit and return to the prompt with **Ctrl+D**.

To append (add) more content to an existing file, use a double redirect:

```
$ cat >> hackingskills
Everyone should learn hacking.
```

The second method for file creation is **`touch`**.

## Creating a directory

`mkdir` creates a new directory.

```
$ mkdir linux
$ cd linux
~/linux $
```

## Removing files and directories

`rm` removes a file:

```
$ rm <file_name>
```

`rmdir` removes an **empty** directory:

```
$ rmdir <directory_name>
```
