# Starting tmux

Simply run `t` and you will be greeted by a new tmux session.

![new session](images/tmux/new_session.png)

# Manipulating panes

## Horizontal split

Type `ctrl-b + %` for a horizontal split.

![horizontal split](images/tmux/horizontal_split.png)

## Vertical split

Type `ctrl-b + "` for a vertical split.

![vertical split](images/tmux/vertical_split.png)

## Closing panes

Type `ctrl-b + x` to close a pane

## Navigating panes

Simply use your mouse to select the pane you want to work in. You can also use

- `ctrl-h` to navigate to the left pane,
- `ctrl-j` to navigate to the lower pane,
- `ctrl-k` to navigate to the upper pane, and
- `ctrl-l` to navigate to the right pane.

# Manipulating windows

tmux calls tabs in a session __windows__.

## Creating windows

![window creation](images/tmux/window_creation.png)

`ctrl-b + c` will create a new window.

## Closing tabs

`ctrl-b + &` will close a window.

## Navigating windows

Simply select the window on the bottom status bar to navigate to it.

# Help Menu

`ctrl-b + ?` will open a help menu with all key bindings.

![help menu](images/tmux/help_menu.png)
