# Bandit Level 4 → 5

## Objective
The password for level 5 is stored in the only human-readable file inside
the `inhere` directory. All other files in that directory are decoys.

## Recon
Connected to the Bandit server via SSH, an encrypted remote shell that lets
you run commands on a different machine over the network:

```bash
ssh bandit4@bandit.labs.overthewire.org -p 2220
```

Enumerated the home directory first:

```bash
ls
```

Found a single subdirectory, `inhere`. Moved into it and listed its contents:

```bash
cd inhere
ls
```

This revealed 9 files with generic names, none of which hinted at which one
was readable text.

## Exploitation
Rather than opening all 9 files by hand, used `find` to search by file
*type* instead of by name:

```bash
find . -type f -exec file {} \; | grep -E "ASCII text"
```

Breaking this down:
- `find .` searches the current directory and everything inside it
- `-type f` filters the search to regular files only, skipping directories
- `-exec file {} \;` runs the `file` command on every match; `{}` is a
  placeholder that gets replaced with each file's actual path, and `\;`
  marks the end of the command being run
- `file` inspects each file's actual contents and reports what kind of
  data it is (text, script, binary, etc.), regardless of its name
- `| grep -E "ASCII text"` pipes all of that output into `grep`, which
  keeps only the lines containing the words "ASCII text", filtering out
  every binary or script decoy

This isolated the one genuinely human-readable file among the 9 decoys
without ever needing to know its name in advance.

## Result
Password for bandit5: `pXa26xhMWaC2SvDotA4r9EgZkulOeSBW`

## Lesson
When you don't know a target's filenames in advance, filter by file
*properties* (type, content, size, permissions) instead of by name. This
is the same recon logic used on a real engagement when enumerating an
unfamiliar filesystem: `find` combined with `-exec` and a pipe into
`grep` lets you search by what a file *is*, not what it's *called*.
