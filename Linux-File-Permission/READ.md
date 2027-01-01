# Linux File Permissions

In this lab, I checked and fixed file and folder permissions inside `/home/researcher2/projects` on a Linux system to follow security best practices and the principle of least privilege.

## What I Did
- **Checked permissions:** Used `ls -la` to view all files and directories, including hidden ones, and read their 10-character permission strings.
- **Updated regular files:** Used `chmod o-w project_k.txt` to stop other users from editing `project_k.txt`, and `chmod g-r project_m.txt` to keep the restricted file private to the owner.
- **Locked down a hidden archived file:** Used `chmod u-w,g-w,g+r .project_x.txt` so no one could edit the archived file while allowing the owner and group to read it.
- **Restricted a folder:** Used `chmod g-x drafts` to stop the group from opening the `drafts` directory, leaving access only to `researcher2`.

## Files
- [File permissions in Linux](./file-permissions-in-linux.md) — Full write-up with commands and explanations.
