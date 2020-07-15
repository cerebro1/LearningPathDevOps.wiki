%title MINIMAL LINUX AND DEVOPS
%author datadewins.com

-> # MEET1

-> # WELCOME ONBOARD DEWINS!!

-> # Agenda

	* Login [ Local & Remote(ssh) ]
	* Kernel & Distros
	* Shell Overview & Commands
	* gtypist
	* vim, .vimrc and vimtutor
	* Find help using man pages
	* Basic Bash Scripting
	* GIT
	* Command Scheduling

---

-> # LOGIN

## TheScene : User Login [ via system boot ] 

    * All linux command line interface begin with prompt "login:" for username
    * Unless it is passwordless user, user has to enter password when prompted.
    * For correct details, login succeeds else user has to re-enter details.

## BehindTheScene 

    * When system is powered on, in last stage of booting, systemd process starts
    * systemd is system and service manager for Linux OS
    * The password of user is verified from /etc/shadow file
    * On login, console loads and user's default pwd is home directory
    * User can change the password for self using "$passwd" command

---

-> # Where is my practice window ?
<br> 

-> # Working with tmux

## Navigating across windows

```
 ctrl + b <0-9>
 
 ctrl + b 1 : Switch to window 1
 ctrl + b 5 : Switch to window 5
```

---

-> # Linux  Kernel &  Distros

## Linux 

	* is multi-user, multi-processing, multi-tasking, time-sharing kernel.
	* is 'Kernel' used by many 'Distributions'.
	* is what interacts with hardware.
	* contains 'modules' for various kernel provided functions.
          such as files systems, hardware devices etc.
	* provides 'system calls' that 'applications' use.

---

## Simple computing model

                        .--------.               * Input  = STDIN   / FD=0
                        |  RAM/  |               * Output = STDOUT  / FD=1
                        | Memory |               * Error  = STDERR  / FD=2
                        '--------'
                           ^  |Read
                      Write|  v
     .------. Input    .-----------.Write     .------.
     | User |--------->|   CPU/    |--------->| Disk |
     |      |<---------| Processor |<---------|      |
     |      |    Output'-----------'      Read'------'
     |      |                |
     |      |          Error |
     '------'<---------------'

---

## Simple UNIX model

```
     .-------------------------------.
     | User                          |
     '---------|-----------------|---'
     .---------|-----------------|------------------------------------.
     |         '---->Shell(s)--->'->Standard utilities (vi, sed, awk) |
     |                       |                      |                 |
     |                  |    '--------------------->'--> System calls |
     | Operating System | Kernel                              |       |
     '---------------------'----------------------------------|-------'
     .--------------------------------------------------------v-------.
     |  Hardware        | Keyboard, Monitor, Hard Disk, Memory,Printer|
     '----------------------------------------------------------------'
```

---

## system calls

```
$ strace ls
execve("/usr/bin/ls", ["ls"], 0x7ffc420d9ef0 /* 18 vars */) = 0
brk(NULL)                               = 0x55a2c5b76000
access("/etc/ld.so.preload", R_OK)      = -1 ENOENT (No such file or directory)
openat(AT_FDCWD, "/etc/ld.so.cache", O_RDONLY|O_CLOEXEC) = 3
fstat(3, {st_mode=S_IFREG|0644, st_size=12044, ...}) = 0
mmap(NULL, 12044, PROT_READ, MAP_PRIVATE, 3, 0) = 0x7ffb8eafd000
close(3)
...
```

<br>

Install strace package, if strace command in not found

```
$ strace ls
bash: strace command not found
$ sudo apt install strace

```

---

## Distros (or Distributions)

	* package Linux kernel along with many useful applications.
	* simplify life of end users with standard set of applications.
	  such as command interpreters/ shells, text editors, compilers etc.
	* are community managed (Debian, Arch etc.)
  	or driven by companies (RHEL, Ubuntu etc.)


-> We shall be using Ubuntu for this guide

---






-> # Quick Recap








---

-> # Shell

	* command interpreter
	* allows interaction with computers.
	* converts human readable commands into machine instructions.
	* lets users run other useful applications, e.g. editors.
	* can be character based (e.g. bash, sh, ksh, csh, zsh etc.)
   		 or graphics based (e.g. Gnome, KDE, Awesome etc.)
	* allows non-interactive executions/ command automations
	* may have its own programing language

---

## Shell commands

```
command <option> <arguments>
```

-> built-in commands (e.g. echo, cd etc. )

```
$ type cd
cd is a shell builtin
```

-> external commands (e.g. mkdir, touch etc.)

```
$ type mkdir
mkdir is /bin/mkdir
```

---

## Shell commands (contd...)

Commands help users perform

* file and directory management
* process management
* user management
* disk/ storage management
* network management
* package management
* application development
* filter/ process output from other commands

---

## Before we move ahead with complex commands...

-> Command syntax

```
$ type echo
echo is a shell builtin

$       is 'command prompt'

type    is 'command'

echo    is 'argument'
```

---

-> Command Syntax

```
$ ls -ldh --all /tmp/
drwxrwxrwt 7 root root 4.0K Nov 27 01:17 /tmp/

$       is 'command prompt'

ls      is 'command'

l,d,h   are 'options' or 'short options', prefixed with -

all     is 'long option', prefixed with --

```

---

## Where can i find these command options and details?

<br>
-> man pages (manual)

man pages have 9 section with detailed help on available commands
 1   Executable programs or shell commands
 2   System calls (functions provided by the kernel)
 3   Library calls (functions within program libraries)
 4   Special files (usually found in /dev)
 5   File formats and conventions eg /etc/passwd
 6   Games
 7   Miscellaneous  (including  macro  packages  and  conventions)
 8   System administration commands (usually only for root)
 9   Kernel routines [Non standard]

<br>
```
$ man 1 ls
$ man 2 read
```

---





-> QUIZ: find out difference between '$' and '#' command prompts






----







-> # Quick Recap









---

## Let's check the PID 1

```
$session@cere:~$ ps aux | head -n 2
USER       PID %CPU %MEM    VSZ   RSS TTY      STAT START   TIME COMMAND
root         1  0.3  0.1 225600  9576 ?        Ss   18:10   0:02 /sbin/init splash 
```

## init ??

```
$session@cere:~$ ls -l /sbin/init 
lrwxrwxrwx 1 root root 20 Feb  5 06:37 /sbin/init -> /lib/systemd/systemd
```

---

## Steps to change user password

* *Change password of logged in user*

```
session@cere:~$ passwd
Changing password for session.
(current) UNIX password: 
Enter new UNIX password: 
Retype new UNIX password: 
passwd: password updated successfully
```

* *Change password of any user*

```
$ passwd session
passwd: You may not view or modify password information for session
```

---

## TheScene : User Login [ via ssh ]

* *Usecase : How to connect to remote server ?* 

	* The Secure Shell (SSH) is a protocol for secure remote login
	* Also for other secure network services over an insecure network
	* It works on the client server architecture where the server can be same machine as client
	* Authentication is either password based or key pair ( passphrase optional ) based
    * Command : ssh username@server-name|IP

```
           client -------via ssh-------> server
              |                            |
       ~/.ssh/id_rsa            ~/.ssh/authorized_keys 
```

---

## Starting SSH connection to localhost 

```

$ ssh session@localhost
session@localhost's password: 
Welcome to Ubuntu 18.04.3 LTS (GNU/Linux 4.15.0-108-generic x86_64)
 * Documentation:  https://help.ubuntu.com
 * Management:     https://landscape.canonical.com
 * Support:        https://ubuntu.com/advantage
 * Canonical Livepatch is available for installation.
   - Reduce system reboots and improve kernel security. Activate at:
     https://ubuntu.com/livepatch
113 packages can be updated.
0 updates are security updates.
$

```

---

## Generating SSH key-pair for client-server authentication

```

$ssh-keygen -t rsa -b 1024
Generating public/private rsa key pair.
Enter file in which to save the key (/home/session/.ssh/id_rsa): 
Enter passphrase (empty for no passphrase): 
Enter same passphrase again: 
Your identification has been saved in /home/session/.ssh/id_rsa.
Your public key has been saved in /home/session/.ssh/id_rsa.pub.
The key fingerprint is:
SHA256:qzfLdZxVL1jPsVhMY9m2OvS8lGikq4vJ/P48JFrDz/k session@cere
The key's randomart image is:
+---[RSA 1024]----+
|              .=o|
|             =o=+|
|        S   =.B.=|
+----[SHA256]-----+

```

---

## Copying SSH public key to remote server for authorising logins

```

$ ssh-copy-id -i localhost
/usr/bin/ssh-copy-id: INFO: Source of key(s) to be installed: "/home/session/.ssh/id_rsa.pub"
/usr/bin/ssh-copy-id: INFO: attempting to log in with the new key(s), to filter out any that are already installed
/usr/bin/ssh-copy-id: INFO: 1 key(s) remain to be installed -- if you are prompted now it is to install the new keys
session@localhost's password: 
Number of key(s) added: 1
Now try logging into the machine, with:   "ssh 'localhost'"
and check to make sure that only the key(s) you wanted were added.

```

---

## Starting SSH connection to localhost again

```

$ ssh session@localhost
Enter passphrase for key '/home/session/.ssh/id_rsa': 
Welcome to Ubuntu 18.04.3 LTS (GNU/Linux 4.15.0-108-generic x86_64)
 * Documentation:  https://help.ubuntu.com
 * Management:     https://landscape.canonical.com
 * Support:        https://ubuntu.com/advantage
 * Canonical Livepatch is available for installation.
    - Reduce system reboots and improve kernel security. Activate at:
     https://ubuntu.com/livepatch
113 packages can be updated.
0 updates are security updates.
$

```

---







-> # Quick Recap



---

-> # So it's going to be lot of typing
<br>

-> # Learn touch typing (gtypist)

```
$ sudo apt install gtypist
or
# apt install gtypist

$ gtypist
```

	* follow instructions given in application
	* complete Series Q, R, T in sequesnce, with 10+ wpm speed
	* continue with Series M, S and N
	* daily practice for a month is best for learning

---

-> # Is there any editor ?
<br>

-> # VIM

<br>

-> # why VIM ?

<br>

-> # VIMTUTOR

```
$ vimtutor
```

---

-> # VIMTUTOR


*helps learning*
                       \^
                       k
  -- key movement : \<h     l\>
                       j
                       \v
<br>

  -- quitting vim
    -- without saving changes : <Esc>:q!
    -- with saving changes    : <Esc>:wq  
                        or    : <Esc>:x

---

-> # VIMTUTOR

*helps learning : deletion*

  -- deleting text character-wise
    -- single character  : <Esc>x
    -- 5 character       : <Esc>5x
    -- N characters      : <Esc>Nx

<br>

  -- deleting text line-wise
    -- single line       : <Esc>dd
    -- 5 lines           : <Esc>5dd
    -- N lines           : <Esc>Ndd

---

-> # VIMTUTOR

*helps learning : insertion*

  -- insert text ( reference cursor position )
    -- current cursor location (insert)  : <Esc>i
    -- next character location (append)  : <Esc>a
  
<br>
  -- insert text ( reference current line )  
    -- beginning of current line         : <Esc>I
    -- end of current line               : <Esc>A

<br>  
  -- insert new line
    -- "open" a new line above           : <Esc>O
    -- "open" a new line below           : <Esc>o

---

-> # VIMTUTOR

*helps learning : editing a new or existing file*

```
$ vim myfile.txt
```

myfile.txt is a new or existing file in "present working dierectory" (pwd)

---

-> # VIMTUTOR

*helps learning : more deletion*

  -- deleting text word-wise
    -- delete to the end of word, including space after the word : <Esc>dw
    -- delete to the end of word, excluding space after the word : <Esc>de

  -- deleting text line-wise
    -- delete to the end of the line     : <Esc>d$
<br>
where
    d           = operator
    w/ e/ $     = motion (w = start on next word, e = end of current word, $ = end of current line)

---

-> # VIMTUTOR

*helps learning : combining operator, count and motions*

  \<Esc\>d5w = d is operator, 5 is count and w is motion
      deletes 5 words
  \<Esc\>5w = d is operator, 5 is count and w is motion
      moves 5 words
<br>

  -- Other motions       : h, j, k, l
  -- Other operators     : c, r, s

try what C, R and S do???

---

-> # VIMTUTOR

*helps learning  : more live operations*

  * <Esc>dd     : delete current line
  * <Esc>5dd    : delete 5 lines including current line
<br>

  * <Esc>yy     : yank (copy) current line
  * <Esc>5yy    : yank (copy) 5 lines including current line
<br>

  * <Esc>p      : put/ paste most recently deleted/ yanked (copied) character, line or set of lines

<br>
what is achieved by
    -- <ESC>y5w
    -- <ESC>y5e

---

-> # VIMTUTOR

*helps learning  : undo and redo*

  * <Esc>u      : undo last command
  * <Esc>U      : undo all changes on last changed line
<br>

  * <Esc>CTRL-R         : redo command
  * <Esc>5CTRL-R        : redo last 5 commands


---

-> # VIMTUTOR

*Helps learning  : file information*

  * <Esc>CTRL-g         : show file information on status line
  * <Esc>G              : move to end of file
  * <Esc>100G           : move to line number 100
  * <Esc>gg             : move to start of file

    g = go

---

-> # VIMTUTOR

*Helps learning  : finding text in file*

  * <Esc>/word_to_serach<Enter> : reach first occurance of word_to_reach after current character
    -- n         : next match forward
    -- N         : previous match

  * <Esc>?word_to_serach<Enter> : reach first occurance of word_to_reach before current character
    -- n         : next match
    -- N         : previous match

  * CTRL-O      : visit previous matches/ jumps backward
  * CTRL-I      : visit previous matches/ jumps forward

---

-> # VIMTUTOR

*Helps learning  : match parantheses*

  * %           : match/ find opposite [{(

---

-> # VIMTUTOR

*Helps learning  : text substitution


:1,20 s/old/new/gic<ENTER>

  1     = start line in buffer to make substitution
  20    = end line upto which make substitution
  s     = substitution operator
  /     = delimiter
  old   = what to replace
  new   = what to replace with
  g     = all occurance in specified start and end
  i     = match 'old' case insensitively
  c     = ask for "confirmation" before substitution

---

-> # VIMTUTOR

*Helps learning  : external commands with in vim*

:! ls<ENTER>    = run ls command without leaving vim
:r !ls<ENTER>   = run ls command without leaving vim AND "read" command output into curret buffer
:r SOMEFILE.txt = "read" SOMEFILE.txt into current buffer

---

-> # VIMTUTOR

*Helps learning  : save current buffer in another file*

<ESC>v{h,j,k,l}:w MyNewFile.txt<ENTER>

    <ESC>v      = enter visual mode
    {h,j,k,l}   = move to the desired  location
    :           = end the selection marking
    w MyNewFile.txt     = "write" selection into MyNewFile.txt

---

-> # VIMTUTOR

*Helps learning  : setting vim editor options*

  :set hlsearch         or      :set hls
  :set incsearch        or      :set is
  :set number

<br>
-- negate option

  :set nohlsearch         or      :set hls
  :set noincsearch        or      :set is
  :set nonumber

---

-> # VIMTUTOR

*Helps learning  : finding help inside vim*

:help w

-- use CTRL-W to alternate between help and buffer windows
-- :q to quit help, just like vim

<br>

try
  :help c_CTRL-D
  :help user-manual
  :help insert-index
  :help vimrc-intro

---






-> # .vimrc DEMO







---

	* Basic Bash Scripting : refer bash-fun
	* GIT : Nidhi GitRepo
    * Command Scheduling

---

