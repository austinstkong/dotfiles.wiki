# Unix terminal cheatsheet

## GNU Readline commands
`nano` and `emacs` compatible

`C-[key]` mean `CTRL + [key]`

`M-[key]` mean `ALT + [key]`

[Source](http://www.bigsmoke.us/readline/shortcuts)

[Another source](http://www.howtogeek.com/howto/ubuntu/keyboard-shortcuts-for-bash-command-shell-for-ubuntu-debian-suse-redhat-linux-etc/)

### Movements
    C-a # beginning-of-line
    C-e # end-of-line
    C-l # clear-screen
    C-f # forward-char
    M-f # forward-word
    C-b # backward-char
    M-b # backward-word

### Line editing
    C-u # unix-line-discard Clear line or clear to start of line
    C-k # kill-line         Clear line from cursor to end of line
    C-d # delete-char
    C-h # backward-delete-char
    M-d # delete to end of words
    C-w # unix-word-rubout unix-filename-rubout Deletes to whitespace before cursor 
    C-y # yank paste prev killed text - paste last deleted
    M-y # yank/paste prev prev killed text - cycle through last deleted?
    C-t # transpose-chars
    M-t # transpose-words
    M-/ # complete-filename    Auto-complete a name (without smart completion)
    M-? # possible-completions List the possible completions of the preceeding text
    M-* # insert-completions   Insert all possible completions of the preceeding text
    C-g # abort

    C-bksp  # ???
    M-bksp  # delete to start of word #backward-kill-word http://shallowsky.com/blog/linux/bash-word-erase.html

### Misc
Reload input files
`C-x C-r`

Edit current line in editor - vim/nano/emacs
`C-x C-e`

Custom - fwd/bck words
`C-arrow`

[CTRL+S freezing terminal](http://unix.stackexchange.com/questions/12107/how-to-unfreeze-after-accidentally-pressing-ctrl-s-in-a-terminal)

`C-S` "freezes" terminal, `C-Q` will infreeze

### Searching history
    C-r # reverse-search-history
    C-s # forward-search-history
    C-g # abort search and restore the original line
    C-j # accept-line end search
    C-m # accept-line
    C-p # previous-history
    C-n # next-history

## Bash stuff
[Source](https://luv.asn.au/overheads/bash.html)

### History
    !!       # rerun last command
    sudo !!  # run last as sudo
    ^foo^bar # search foo and replace bar in last command once

    !!                     # The previous command
    !-5                    # The fifth last command
    !372                   # Command number 372
    !foo                   # The last command starting with `foo'
    !?bar?                 # The last command containing the string `bar'
    ^foo^bar               # The previous command, with `foo' replaced by `bar'
    !^                     # The first argument of the previous command
    !$                     # The last argument of the previous command
    !*                     # All the arguments of the previous command
    !?foo?:3:h:gs/bar/baz/ # Argument 3 of the last command containing the string `foo' with the trailing pathname component stripped off and all occurrences of `bar' replaced by `baz'

### Prompts
[Source](http://tldp.org/LDP/abs/html/internalvariables.html)

 - `$PS1` This is the main prompt, seen at the command-line.
 -`$PS2` The secondary prompt, seen when additional input is expected. It displays as ">".
 -`$PS3` The tertiary prompt, displayed in a select loop.
 - `$PS4` The quartenary prompt, shown at the beginning of each line of output when invoking a script with the -x [verbose trace] option. It displays as "+".

## Globbing

    *        # All files (except those starting with `.')
    foo*bar  # All files starting with `foo' and ending with `bar'
    ba?      # All three-character files starting with `ba'
    foo?*bar # All files starting with `foo' and ending with `bar' with at least one character between them
    [A-Z]*   # All files starting with a capital letter
    *.[ch]   # All files ending in `.c' or `.h'
    *[^0-9]  # All files which don't end in a number

    a{b,c,d}e                   # Expands to `abe ace ade'
    /usr/{bin,lib,man}          # Expands to `/usr/bin /usr/lib /usr/man'
    /usr/{,local/}{bin,lib,man} # Expands to `/usr/bin /usr/lib /usr/man /usr/local/bin /usr/local/lib /usr/local/man'

## I/O redirection

    foo > bar        # Redirects the output of `foo' to the file `bar'
    foo 2> bar       # Redirects the error output of `foo' to the file `bar'
    foo >> bar       # Appends the output of `foo' to the file `bar', rather than clobbering it
    foo < bar        # Causes `foo' to read its input from the file `bar'
    foo | snafu      # Takes the output of `foo' and feeds ("pipes") it into `snafu' as input
    foo 2>&1         # Sends the error output to the same place as the standard output (useful for sending both to the same place)
    foo > bar 2> baz # Redirects the output of `foo' to the file `bar', and the error output to the file `baz'
    foo > bar 2>&1   # Redirects the output of `foo' to the file `bar', and then redirects the error output to the same place
    foo 2>&1 > bar   # Redirects the error output to where the standard output (was) going, and then redirects the standard output (only) to `bar'
    foo &> bar       # Same as `foo > bar 2>&1' (short-cut)
    foo 2>&1 | snafu # Pipes both the standard output and the error output of `foo' into the input of `snafu' (the pipe redirection is always done first, so when the error output is sent to the same place as the standard output, the standard output is already being sent to the pipe)

### File descriptor

    0 # stdin
    1 # stdout
    2 # stderr

## Shell commands

### Basics

Run commands without alias

    \ls

Create symbolic link

    ln -s /share/share3/austin/tpdf ./tpdf

Shows _physical_ directory path, ignoring symlinks

    pwd -P

Shows _logical_ directory with symlinks

    pwd -L

Recursively list sub directories; sort by  `-t` time, `-S` size, `-r` reverse order

    ls -R

Display / after directories, @ for sym link, * for executables etc

    ls -F


### `cat`, `head`, `tail`, `less`

Show line number

    cat -n file

Scrollable wall of text

    less file

Squeeze blank lines (for cat too)

    cat -s file
    less -s file

Chomp long lines

    less -S file

Open many files, move with `:n` for next file and `:p` for previous file

    less file1 file2 file3

Show control chars

    less -r file

Show only first/last 10 lines

    head file
    tail file

Last 25 lines

    tail -n25 file

Last 25 char

    tail -c25 file

Print last 10 lines then monitor for updates

    tail -f file

Monitor if file is renamed/recreated/deleted

    tail -F file

Counts default `-w' words, `-l` lines, `-c` bytes, also `-m` chars
    wc *.f90

### `diff`

 - `-q` brief, difference only
 - `-y` side by side, 2 columns
 - `-r` recursively for sub-directories
 - `-s` explicitly state if files are identical

Compare binary files

    cmp -l file1 file2


### `grep`, `cut`, `sed`

[Source](http://www.codecoffee.com/tipsforlinux/articles/25.html)

Extended grep

    grep -E "(a*)|(b*)\1"

Search folder (`-r`) recursively for files with specific text string (`-e`) matching words only (`-w`), show line number (`-n` )

    grep -rnw directory -e target_string

Filter and count only lines with regex, `-v` to invert match, `-i` ignore case

    grep -w 'regex' -c file
    grep -w 'regex' -c -v -i file

List, find and sort in reverse

    ls | grep 'pattern' | sort -r

Sort third field numerically, comma seperated (default delimiter is space)

    sort -k3n -t','

Print out lines 5-8/31st line and first 10 chars only

    sed -n '5,8p' tpdf_SLURM
    sed -n '31p' tpdf_SLURM | cut -c-10

Extract data from CSV: comma seperated, print first and third columns only

    cut -d',' -f1,3 file

Take first field, sort, select only unique entries and count

    cat file | cut -d',' -f1 | sort | uniq | wc -l

Count number of identical entries, sequential only so needs to be sorted first

    cat file | cut -d',' -f1 | sort | uniq -c

Take 10th/first 10/10th to last/10th to 20th characters per line

    cat file | cut -c10
    cat file | cut -c-10
    cat file | cut -c10
    cat file | cut -c10-20

### `find`

Search for files, kill errors

    find / -name '*.f90' 2> /dev/null

Search and execute a command on those found, chained

    find .. -name "*.mod" -exec rm {} \; ; find .. -name "*.o" -exec rm {} \; ;


### `rsync` and `scp`

Syncing files between two locations
    rsync -rvu -e 'ssh -p 2222' local_folder user@255.255.255.255:~/remote
    rsync -rvu local_folder user@server:~/remote/folder

 - `-h` human readable
 - `-r` recursive 
 - `-u` update 
 - `-P` partial&progress
 - `-v` verbose 
 - `-n` dryrun

Copy files

    scp -P 2052 ~/.ssh/id_dsa.pub remote:~/


### `tee`

Print to `stdout` and writes to file(s)

    ls | tee –a appendFile
    ls | tee multiple files file1


## Misc commands

[Change grub listing](http://ubuntuforums.org/showthread.php?t=1287602)

    who       # is logged on
    whoami    # my username
    id        # group info
    env       # run a program in a modified environment
    date
    hostname
    uname     # linux os info
    finger    # lookup user
    chfn      # update finger info, also see ~/.path, ~/.projects
    which cat # locates a command, shows path
    printenv  # print all defined (environemnt) variables
    lspci     # list pci devices
    lsblk

Get CPU info

    /bin/cat /proc/cpuinfo | grep 'processor|model name|chache size|core|sibiling|physical'


### Archiving and compressing
[Source](http://www.thegeekstuff.com/2010/04/unix-tar-command-examples/)

Create archiving **c**reate, **v**erbose, **f**ilename

    tar cvf archive_name.tar dirname/

Create compressed archive. `bzip` takes more time to compress and decompress than `gzip`, but higher compression
 - **z** gzip .tgz .tar.gz
 - **j** bzip2 .tbz .tb2 .tar.bz2

    tar cvzf archive_name.tar.gz dirname/
    tar cvfj archive_name.tar.bz2 dirname/

Extract whole archive

    tar xvf archive_name.tar
    tar xvfz archive_name.tar.gz

View without extracting

    tar tvf archive_name.tar
    tar tvfz archive_name.tar.gz

Extract a single file or dir(s)

    tar xvf archive_file.tar /path/to/file
    tar xvf archive_file.tar /path/to/dir1/ /path/to/dir2/

Add a file to exisitng tarball (uncompressed only)

    tar rvf archive_name.tar newfile

Verify contents (no compression)

    tar cvfW file_name.tar dir/

Difference between gzip archive file and file system

    tar dfz file_name.tgz


### Check disk usage/free space
Get total usage only

    du -ch | grep total

 - `-h` show human readable file sizes
 - `-s` grand total usage of directory
 - `-c` adds total to last line of normal listing

Free space
    df -h

How much disk quota do I have? "Blocks" is how many disk blocks you are using, in chunks of 1 kB

    quota -s


### Background tasks
Run a background process

    nohup tar cvzf 1401.tar.gz 1401/ > 1401.out &> 1401.err1 &

`CTRL + Z` to move currently running tasks to background

`fg` to bring back to foreground
### Check running processes
`-f` for more info,  `-H` for tree view

    ps -edHf | grep austin
    ps aux
    ps axjf


### Mount a partition/iso image

    sudo mount -t ext4 /dev/sda3 /mnt/scratch
    sudo mount -t iso9600 -o loop /path/to.iso /mnt/iso

[Source](http://community.linuxmint.com/tutorial/view/1513)
>Technically a loop device is a block device that writes to a file, rather than a piece of hardware. So you always use/need to use the loop back device when mounting a file.
>Auto mount drives through /etc/fstab or PySDM (Python Storage Disk Manager) or Disks in menu

    /dev/disk/by-uuid/* /scratch ext4 rw,suid,dev,exec,auto,user,async

Unmount

    sudo umount /mnt/scratch

List disks/drives

    sudo fdisk -l


### File permissions

	0    No permission                                              ---
	1    Execute permission                                         --x
	2    Write permission                                           -w-
	3    Execute and write permission: 1 (execute) + 2 (write) = 3  -wx
	4    Read permission                                            r--
	5    Read and execute permission: 4 (read) + 1 (execute) = 5    r-x
	6    Read and write permission: 4 (read) + 2 (write) = 6        rw-
	7    All permissions: 4 (read) + 2 (write) + 1 (execute) = 7    rwx

Change file permission
    chmod ugo+-=rwx file

Change ownership of a directory/file

    sudo chown -R user/scratch

Change group of file

    chown :friends file

Change user and group

    chown user:friends file

Show/set default file permissions

    umask -S # Show symbolically
    umask 0027 #u=rwx,g=rx
    umask 0077 #u=rwx


### Monitor things
Executes a command repeatedly every 5 sec

    watch -n 5 "ps -e | grep php"

Print last 10 lines then monitor for updates and print them

    tail -f file

Monitor if file is renamed/recreated/deleted

    tail -F file


## Shell scripting

### Command line arguments
    $# # Number of command-line arguments
    $* # All of the positional parameters, seen as a single word. Must be quoted
    $@ # Same as $*, but each parameter is a quoted string, that is, the parameters are passed on intact, without interpretation or expansion. This means, among other things, that each parameter in the argument list is seen as a separate word. Must be quoted
    $! # PID of last job run in background
    $- # Flags passed to script
    $? # Exit status of a command, function, or the script itself
    $$ # PID


### Conditional statements


### Loops