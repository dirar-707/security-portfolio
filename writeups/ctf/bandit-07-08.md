# Bandit Level 7 → 8

## Objective
The password for level 8 is stored in the file `data.txt`, located next
to the word "millionth" somewhere in that file.

## Recon
Connected via SSH and found a single file in the home directory:

```bash
ssh bandit7@bandit.labs.overthewire.org -p 2220
ls
```

`data.txt` was present. Given its likely size, opening it with `cat`
directly wasn't practical, the task description pointed to a specific
keyword to search for instead.

## Exploitation
Used `grep` to search directly for the keyword named in the task:

```bash
grep millionth data.txt
```

`grep` scans through a file line by line and prints any line containing
the given pattern, here the literal word "millionth". Since the
password sits on the same line as that keyword, this returned exactly
one line containing both the word and the password next to it.

## Result
Password for bandit8: `EjmOSvuAu7sGAHqHVcBDPirRe9T03kxl`

## Lesson
When a task gives you an exact keyword to search for, `grep <keyword>
<file>` is usually the entire solution, no need for `find`, piping, or
filtering by file properties. Recognizing which tool actually fits the
task description saves real time.
