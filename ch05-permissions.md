# Linux ch.5: File permissions and directory layout

## Identity
Owner (user), group, others. `root` ignores permission checks.
`whoami`, `id`, `groups`. Files: `/etc/passwd`, `/etc/shadow`, `/etc/group`.

## Reading `ls -l`
```
-rwxr-xr-- 1 user group 4096 Dec 3 12:00 file
```
- 1st char: type (`-` file, `d` dir, `l` link, `b` block dev, `c` char dev, `p` pipe, `s` socket)
- Next 9 chars: owner / group / others, each `rwx`
- Numeric: r=4, w=2, x=1. `rwxr-xr--` = 754.

## Meaning for files vs directories
| Bit | File | Directory |
|---|---|---|
| r | read content | list names (`ls`) |
| w | modify content | create / delete / rename entries |
| x | execute | enter (`cd`) |

Deleting a file depends on the **w permission of its parent directory**, not on the file itself.

## Changing permissions
```bash
chmod 755 file
chmod u+x,g-w,o=r file
chmod -R 755 dir          # -R = recursive
chown user:group file
chgrp group file
umask                     # default 0022 -> file 644, dir 755
umask 077
```
- Prefer `find dir -type d -exec chmod 755 {} \;` and `-type f ... 644` over `chmod -R 755`, or use `chmod -R u+rwX,go+rX`.

## Special permissions
| Name | Octal | Effect |
|---|---|---|
| SUID | 4000 | Run with the file owner's privileges (`/usr/bin/passwd`) |
| SGID | 2000 | Run with group privileges; on dirs, new files inherit the group |
| Sticky | 1000 | Only owner/root can delete files in the dir (`/tmp`) |

## File types
Linux does not rely on extensions: `.sh` is not automatically executable. Use `file name` to inspect. Max filename length 255 bytes.

## FHS directory layout
| Dir | Content |
|---|---|
| `/bin`, `/sbin` | Essential commands |
| `/usr` | Installed software: `bin`, `lib`, `include` |
| `/etc` | Configuration |
| `/dev` | Device files (key for drivers) |
| `/proc`, `/sys` | Virtual fs exported by the kernel |
| `/home`, `/root` | User home dirs |
| `/var` | Variable data, logs (`/var/log`) |
| `/tmp` | Temporary files |
| `/lib` | Shared libraries |
| `/boot` | Kernel and boot loader |
| `/mnt`, `/media` | Mount points |
| `/opt` | Third-party software |

Absolute path starts with `/`; `.` current dir; `..` parent dir.

## Lab cleanup
```bash
cd ~
chmod -R u+rwx ~/lab5
rm -r ~/lab5
```
Always double check the path before `rm -rf`.

## Self-test
1. `-rwxr-x--x` = ? (751)
2. Directory without `x`: cannot `cd` into it or access its entries.
3. Default umask 022: file 644, dir 755.
4. Make `a.sh` executable only for the owner, read-only for others: `chmod 744 a.sh`.
