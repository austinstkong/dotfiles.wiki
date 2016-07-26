# Shell scripting

## Command line arguments
    $# # Number of command-line arguments
    $* # All of the positional parameters, seen as a single word. Must be quoted
    $@ # Same as $*, but each parameter is a quoted string, that is, the parameters are passed on intact, without interpretation or expansion. This means, among other things, that each parameter in the argument list is seen as a separate word. Must be quoted
    $! # PID of last job run in background
    $- # Flags passed to script
    $? # Exit status of a command, function, or the script itself
    $$ # PID


## Conditional statements


## Loops