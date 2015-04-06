## Keyboard shortcuts
You'll find more [key bindings here](http://www.aboutlinux.info/2005/08/bash-shell-shortcuts.html).
### Move
    Ctrl + A   Go to the beginning of the line you are currently typing on
    Ctrl + E   Go to the end of the line you are currently typing on

### Edit
    Ctrl + d   Forward delete
    Ctrl + W   Delete the word before the cursor
    Ctrl + K   Clear the line after the cursor
    Ctrl + U   Clears the line before the cursor position.

### Shortcuts
    Ctrl + R   Search through previously used commands
    Tab    Auto-complete files and folder names
    <command> !$   Applies command to the path of the previous command
        $ ls bin
        ...output...
        $ ls -a !$
        ls -a bin
        ...output...

### Control
    Ctrl + C   Kill whatever you are running
    Ctrl + D   Exit the current shell
    Ctrl + Z   Puts whatever you are running into a suspended background process. fg restores it.

### Mostly useless
    Ctrl + L   Clears the Screen, similar to the clear command
    Ctrl + H   Same as backspace
    Ctrl + T   Swap the last two characters before the cursor
    Esc + T    Swap the last two words before the cursor
    Alt + F    Move cursor forward one word on the current line
    Alt + B    Move cursor backward one word on the current line

## Color prompt
Add this to .bashrc:

    echo "original prompt: $PS1"
    export PS1="\[\e[37;41;1m\]\h:\W \u$\[\e[0m\] "

[Shell Hacks: Bash Colors](http://www.shellhacks.com/en/Bash-Colors) explains this.

## Note for Mac OS
Usually .bashrc is run per terminal window, .bash_profile is run only at login. Mac OS Terminal.app runs .bash_profile for each new terminal window.

The best practice: Put PATH and other settings in .bashrc, then add this to .bash_profile

    if [ -f ~/.bashrc ]; then
       source ~/.bashrc
    fi

## Aliases
You can create your own command shortcuts with aliases. Here are [30 examples](http://www.cyberciti.biz/tips/bash-aliases-mac-centos-linux-unix.html). To remove an alias, use `unalias`.

    alias ll='ls -la'
    alias ..='cd ..'
    alias ping='ping -c 5 -s.2'
    alias dfs='bin/hadoop dfs'
    alias bashrc="vim ~/.bashrc && source ~/.bashrc

