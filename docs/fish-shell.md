# Fish shell

Fish is the selected interactive shell. The uploaded PHONE archive reports Fish 4.8.0.

## Configuration file

Path: ~/.config/fish/config.fish

The following is the active configuration represented by the uploaded PHONE archive. Device-specific values are not embedded.

~~~fish
# =========================================
# Fish configuration
# =========================================

if status is-interactive
    # Interactive shell settings
end

# Prompt
function fish_prompt
    set_color cyan
    echo -n (prompt_pwd)

    if git rev-parse --is-inside-work-tree &>/dev/null
        set_color yellow
        echo -n ' ['(git branch --show-current)']'
    end

    set_color green
    echo -n ' ➜ '
    set_color normal
end

# Aliases
alias ll='ls -lah'
alias la='ls -A'
alias c='clear'
alias ..='cd ..'
alias ...='cd ../..'
alias gs='git status'
alias ga='git add'
alias gc='git commit'
alias gp='git push'
alias gl='git log --oneline --graph --decorate'

# Fish appearance
set -g fish_color_autosuggestion brblack

# SSH SERVER AUTO-START
if status is-interactive
    if not pgrep -x sshd >/dev/null 2>&1
        sshd
    end
end

function backup2
    bash ~/scripts/backup-termux-portable.sh
end

function backup
    bash ~/scripts/backup-termux.sh $argv
end
~~~

## Prompt implementation

- fish_prompt is invoked by Fish to render the prompt.
- prompt_pwd displays a compact current path.
- git rev-parse --is-inside-work-tree tests whether the current directory belongs to a Git worktree.
- git branch --show-current prints the current branch.
- Directory text is cyan, branch text yellow and prompt arrow green.
- set_color normal resets terminal styling.

The active prompt does not display the username or a PHONE/TABLET label. Commented-out lines do not execute.

## Alias reference

| Alias | Command | Purpose |
|---|---|---|
| ll | ls -lah | Detailed listing, including hidden files and readable sizes |
| la | ls -A | List hidden entries except dot and dot-dot |
| c | clear | Clear terminal display |
| .. | cd .. | Move up one directory |
| ... | cd ../.. | Move up two directories |
| gs | git status | Show repository state |
| ga | git add | Stage supplied paths |
| gc | git commit | Create a commit |
| gp | git push | Push to configured remote |
| gl | git log --oneline --graph --decorate | Compact commit graph |

Aliases are shortcuts; they do not change Git behaviour.

## Autosuggestion colour

~~~fish
set -g fish_color_autosuggestion brblack
~~~

-g sets a global Fish variable for the session. fish_color_autosuggestion controls suggested command text colour; brblack selects the terminal's bright-black colour.

## SSH startup on interactive Fish

~~~fish
if status is-interactive
    if not pgrep -x sshd >/dev/null 2>&1
        sshd
    end
end
~~~

The outer condition limits execution to interactive Fish sessions. pgrep -x sshd checks for an exact process name; if none is found, Fish starts the server.

This is interactive-shell startup, not Android boot startup. Android battery and background-process management may later stop the server. It does not guarantee continuous availability.

## Backup functions

~~~fish
function backup2
    bash ~/scripts/backup-termux-portable.sh
end

function backup
    bash ~/scripts/backup-termux.sh $argv
end
~~~

backup2 calls the legacy portable-only script. backup calls the newer two-mode script. $argv forwards arguments to Bash. Examples: backup and backup private.

## Edit, validate and reload

~~~fish
micro ~/.config/fish/config.fish
fish -n ~/.config/fish/config.fish
source ~/.config/fish/config.fish
type -a backup
type -a backup2
~~~

The first command opens the file in Micro. fish -n checks syntax without executing the configuration. source reloads the file in the current shell. type -a shows how the function names resolve.

Make targeted edits. Do not replace the complete working file to add one alias or function.
