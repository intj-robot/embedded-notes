# Linux ch.4: First login and online help

## Command format
```bash
command [-options] parameter1 parameter2
```
- Case sensitive; spaces separate fields; `\` + Enter continues a long line.

## Hotkeys
| Key | Effect |
|---|---|
| `Tab` | Complete command / filename (press twice to list) |
| `Ctrl+C` | Send SIGINT, interrupt the running program |
| `Ctrl+D` | Send EOF; on an empty prompt it exits the shell |
| `Shift+PageUp/Down` | Scroll the terminal |

## Getting help
| Method | When to use |
|---|---|
| `cmd --help` | Quick option summary |
| `man cmd` | Full manual; `/word` search, `n`/`N` next/prev, `q` quit |
| `info cmd` | GNU hypertext docs |
| `/usr/share/doc/` | Docs shipped with packages |

### man sections
| No. | Content |
|---|---|
| 1 | User commands |
| 2 | System calls (`man 2 open`) |
| 3 | C library functions (`man 3 printf`) |
| 5 | File formats (`man 5 passwd`) |
| 8 | Admin commands |

- `man -f cmd` = `whatis`: one-line description.
- `man -k word` = `apropos`: search by keyword (e.g. `man -k compress`). Run `sudo mandb` if empty.
- C manuals need `sudo apt install manpages-dev`.

## Basic commands
```bash
date +"%Y-%m-%d %H:%M:%S"
cal 2026
echo "scale=3; 10/3" | bc
```

## Shutdown
```bash
sync                 # flush page cache to disk
shutdown -h now
shutdown -r now
```
Why `sync`: writes go to the page cache first. Cutting power before flushing loses data (important on SD cards / flash of dev boards).

## Q&A
- `-h` vs `--help`: `-h` is a short option and its meaning depends on the command (`ls -lh` = human readable). `--help` is a long option and normally prints help.
- `Ctrl+C` interrupts a process; `Ctrl+D` ends input.
