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

### Globbing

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

### I/O redirection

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

## Prompts
[Source](http://tldp.org/LDP/abs/html/internalvariables.html)

 - `$PS1` This is the main prompt, seen at the command-line.
 -`$PS2` The secondary prompt, seen when additional input is expected. It displays as ">".
 -`$PS3` The tertiary prompt, displayed in a select loop.
 - `$PS4` The quartenary prompt, shown at the beginning of each line of output when invoking a script with the -x [verbose trace] option. It displays as "+".

## Link dump

