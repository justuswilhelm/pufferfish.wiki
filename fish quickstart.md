# Useful abbreviations

## Fish

Abbreviation | Description
:----------- |:----------
`reload` | Reload fish session. Useful if config.fish has changed.

## File

Abbreviation | Description
:----------- |:----------
`l` | Make it easier to ls a folder by saving one character.

## Git

Abbreviation | Description
:----------- |:----------
`ga` | Stage changed files in git index
`gap` | Stage changes in files in patch mode
`gc` | Check out a branch or file
`gcb` | Check out a new branch
`gd` | Show the current diff for unstaged changes
`gdc` | Show the current diff for staged changes
`gds` | Show commit statistics for staged changes
`gfa` | Fetch from all remote branches
`gi` | Initialize an empty repository
`gl` | Show the git log
`gm` | Commit the current staged changes
`gma` | Amend to the previous commit
`gmm` | Commit the current staged changes with a message
`gp` | Push to remote
`gpf` | Push to remote and force update (potentially dangerous)
`gpr` | Bring current branch up to date with a rebase
`gpu` | Push and create branch if it has not yet been created remotely
`gr` | Show remote repositories
`gra` | Abort a rebase
`grc` | Continue with the next rebase step
`gri` | Perform interactive rebase
`gro` | Rebase current branch from origin master
`groh` | Reset current branch to origin master (dangerous)
`gs` | Show current status

## Python

Abbreviation | Description
:----------- |:----------
`pi` | Install a package with pip
`pir` | Install requirements with pip based on requirements.txt
`s` | Activate virtual env in env/bin/activate.fish

## tmux

Abbreviation | Description
:----------- |:----------
`t` | Start tmux
`ta` | Attach to existing session

## Neovim

Abbreviation | Description
:----------- |:----------
`e` | Start neovim

# Useful functions

Function Name | Description
:------------ |:----------
`dotfiles` | Pull latest dotfiles from pufferfish repository
`fish_greeting` | Show greeting
`fish_prompt` | Show prompt
`fish_right_prompt` | Show right prompt
`git_status` | Show git status
`is_darwin` | Return 0 if system is macOS
`is_linux` | Return 0 if system is linux
`makeenv` | Create python 3 environment and install requirements
`moon` | Show moon
`pubkey` | Copy id_rsa.pub into clipboard
`pvdd` | Pipe file into dd using pipeviewer
`random_mac` | Echo random MAC address
`rmenv` | Remove Python 3 environment folder at env/
`weather` | Echo weather forecast from wttr.in
`webcheck` | Check whether certain standard web files exist
