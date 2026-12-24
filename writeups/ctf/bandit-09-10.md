# Bandit Level 9 → 10

## Objective
The password for level 10 is stored in `data.txt`, a file containing
mostly non-printable binary data, with the actual password being one of
the few human-readable strings inside it, preceded by several `=`
characters.

## Recon
Connected via SSH and inspected the file:

```bash
ssh bandit9@bandit.labs.overthewire.org -p 2220
file data.txt
```

`file` reported this as binary data, not plain text, meaning `cat` would
print garbage instead of anything useful.

## Exploitation
Used `strings` to extract only the readable text embedded inside the
binary file, then filtered for the `=` marker mentioned in the task:

```bash
strings data.txt | grep '='
```

Breaking this down:
- `strings` scans a file byte by byte and prints only the runs of
  printable ASCII characters it finds, skipping everything else. This
  is the correct tool for pulling readable text out of a file that
  isn't meant to be read directly
- `grep '='` filters that output down to lines that actually contain an
  equals sign, which is the exact marker the task said would precede
  the real password among the noise

This left a short list of candidate lines, with the real password
clearly distinguishable by the leading `=` characters.

## Result
Password for bandit10: `pYfOY6HwUsDj5rL9UvyhU7MCmv8vN5Ro`

## Lesson
`strings` is the standard first move whenever `file` reports something
as binary rather than plain text. Combined with a `grep` filter for a
known marker, it turns an unreadable binary blob into a short, readable
list of real candidates, without ever needing to inspect the raw bytes
directly.
