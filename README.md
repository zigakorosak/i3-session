# i3-session

Save the **i3** layout and the apps in it before you shut down, and get it back at the next login: same workspaces, same monitors, same splits, with each window relaunched into its old slot.

It's a single Python file (standard library only). It uses i3's own `append_layout` placeholders, so windows land exactly where they were instead of wherever i3 would tile them.

## What it restores

| Window | How it comes back |
|---|---|
| Terminals (`xfce4-terminal`, `alacritty`) | reopened in the same working directory, with the program that was running in them (see below) |
| Claude Code sessions in a terminal | reopened with `claude --resume <id>` in the session's directory |
| Thunar | reopened on the same folder |
| Firefox | started once; Firefox restores its own windows, which are then swapped into their old slots by title |
| Flatpak apps | `flatpak run <app-id>` |
| Anything else | relaunched with the command line its process was started with (`/proc/<pid>/cmdline`) |

### Programs running in terminals

For each terminal, `save` finds the program in the foreground of its shell (e.g. `btop`, `watch -n 2 sensors`, `tail -f log`), and its real working directory. What happens at restore depends on the program:

- **Started again automatically:** monitors, viewers, pagers and editors: `btop`, `htop`, `top`, `atop`, `bpytop`, `nvtop`, `glances`, `nmon`, `watch`, `tail`, `less`, `more`, `man`, `journalctl`, `cava`, `vim`, `nvim`, `vi`, `nano`, `micro`, `hx`, `ranger`, `nnn`, `lf`, `yazi`, `mc`, `ncdu`, `aerc`, `neomutt`. Edit the `RERUN` set at the top of the script to change the list.
- **Everything else**, and any command containing `sudo`, `doas`, `su`, `pkexec` or `run0`: the terminal opens in the right folder with the command as the newest entry in its history, so **Up, Enter** runs it again. Nothing like `sudo pacman -Syu` or `rm` ever runs by itself at login.

Only the first command of a pipeline is captured (`tail -f log | grep x` comes back as `tail -f log`). Programs started from the history route need bash, which is what the restored terminal runs.

Skipped on purpose: Firefox private windows (Firefox can't restore them) and Prism Launcher's game console windows.

Workspace placement per monitor, the visible workspace on each monitor and the focused workspace are restored too. Floating windows keep their position.

## Requirements

- i3 on X11
- Python 3
- `xdotool` (to find which process owns a window)
- Optional: `flatpak`, for Flatpak apps

```sh
sudo pacman -S --needed python xdotool
```

## Install

```sh
git clone https://github.com/zigakorosak/i3-session.git
install -Dm755 i3-session/i3-session ~/.local/bin/i3-session
```

## Running with i3wm

1. **Restore at login.** Add this to `~/.config/i3/config` (use `exec`, not `exec_always`, so a config reload doesn't run it again):

   ```
   # Restore the session saved at shutdown, once per login
   exec --no-startup-id sh -c 'sleep 3; ~/.local/bin/i3-session restore'
   ```

   The 3-second delay lets i3 and the monitors settle first. If there's no saved snapshot, `restore` does nothing.

2. **Save before shutting down.** Call `~/.local/bin/i3-session save` right before reboot / poweroff, in whatever you use to shut down. For example, in a rofi power menu script:

   ```sh
   "$reboot")
       ~/.local/bin/i3-session save
       systemctl reboot
       ;;
   "$shutdown")
       ~/.local/bin/i3-session save
       systemctl poweroff
       ;;
   ```

   Or bind it to a key in the i3 config:

   ```
   bindsym $mod+Shift+e exec --no-startup-id sh -c '~/.local/bin/i3-session save && systemctl poweroff'
   ```

   Shutting down any other way (e.g. `systemctl reboot` from a terminal) doesn't save, and the next login simply starts empty.

3. **Try it** without rebooting: run `i3-session save`, look at `~/.local/share/i3-session/session.json`, then log out and back in.

**Tools that change the layout on their own**, like `autotiling`, should start after the restore has finished, or they'll re-split the restored layout. For example:

```sh
#!/bin/sh
sleep 6
while pgrep -f '/i3-session restore' >/dev/null; do sleep 1; done
exec autotiling
```

## Files

Everything lives in `~/.local/share/i3-session/` (set `I3_SESSION_DIR` to use another folder, e.g. to try `save` without touching the real snapshot):

- `session.json`: what to launch, which workspaces go on which monitor, Firefox window titles. You can edit it before restoring.
- `ws_N.json`: the layout of workspace N, in i3's `append_layout` format.
- `history.bashrc`: sourced by terminals restored through the history route; it loads your `~/.bashrc` and adds the command to history.
- `restore.log`: what the last restore launched and any placeholders that stayed empty.
- `last-restored/`: the snapshot is moved here after a restore, so each snapshot is restored only once.

## How it works

`save` walks i3's tree (`i3-msg -t get_tree`). For each window it writes a placeholder with a temporary mark and a swallow rule that only that window will match, plus the command to relaunch it.

`restore` recreates each workspace with `append_layout`, starts the commands and waits (up to 90 s) until the placeholders are filled. Firefox windows can only be matched by class, so they are swapped into the right slots by title afterwards. Placeholders that stay empty are closed, and the temporary marks are removed.

## Limitations

- Supported terminals: **xfce4-terminal** (placed with `--role`) and **Alacritty** (placed with `--class Alacritty,rs_N`, so restored windows keep the instance name `rs_N`). Each window's shell is found through the `WINDOWID` variable these terminals set. Other terminals are relaunched by their command line but come back empty, in your home folder. Adding one is an entry in the `TERMINALS` table. Other terminals are relaunched by their command line but start in your home folder.
- Thunar's folder is found by its name (the window title only shows the last path component). With several folders of the same name, the one closest to other restored paths wins.
- Apps that restore their own windows (Firefox, VS Code) are started once, not once per window.
- Apps whose windows keep changing class or title while they start can occasionally miss their slot; the empty placeholder is then closed and the window tiles normally.
- Wayland (Sway) is not supported.

## License

MIT
