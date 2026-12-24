# Bandit Level 6 → 7

## Objective
The password for level 7 is stored somewhere on the entire server (not
just the home directory), and has three known properties: owned by user
`bandit7`, owned by group `bandit6`, and exactly 33 bytes in size.

## Recon
Connected via SSH and checked the home directory first, as usual:

```bash
ssh bandit6@bandit.labs.overthewire.org -p 2220
ls
```

The home directory was empty, meaning the password file isn't local to
this level's folder, it's somewhere else on the filesystem. This meant
searching from the filesystem root instead of a specific directory.

## Exploitation
Searched the entire filesystem using the three stated properties as
filters, and discarded permission errors since many system folders
aren't readable by this user:

```bash
find / -user bandit7 -group bandit6 -size 33c 2>/dev/null
```

Breaking this down:
- `find /` starts the search at the filesystem root, searching every
  directory on the entire machine
- `-user bandit7` keeps only files owned by the user `bandit7`
- `-group bandit6` keeps only files owned by the group `bandit6`
- `-size 33c` keeps only files that are exactly 33 bytes
- `2>/dev/null` discards error messages (`stderr`, file descriptor 2),
  sending them to `/dev/null`, a special file that silently absorbs
  anything written to it. A whole-filesystem search generates dozens of
  "Permission denied" errors from folders this user can't read; this
  keeps the output clean and shows only real matches

This returned exactly one file path, which was then read directly:

```bash
cat <path returned by find>
```

## Result
Password for bandit7: `VR1ljMayciFxbnUokuQmJFw6QC9VKtub`

## Lesson
A task that doesn't specify a directory is a signal the target file is
somewhere else entirely on the system. Searching from `/` is standard
once a local search comes up empty, and `2>/dev/null` is essential for
keeping a whole-filesystem search readable, since permission errors would
otherwise bury the real result.
