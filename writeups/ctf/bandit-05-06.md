# Bandit Level 5 → 6

## Objective
The password for level 6 is stored in a file somewhere under the `inhere`
directory, with three known properties: human-readable, exactly 1033 bytes
in size, and not executable.

## Recon
Connected via SSH and moved into the target directory:

```bash
ssh bandit5@bandit.labs.overthewire.org -p 2220
cd inhere
ls
```

This revealed multiple nested subdirectories, each containing several
files, far too many to check by hand.

## Exploitation
Instead of opening files one by one, used `find` to filter directly by
the properties stated in the task:

```bash
find . -type f -size 1033c ! -executable
```

Breaking this down:
- `find .` searches recursively through every subdirectory from here down
- `-type f` keeps only regular files, skipping directories
- `-size 1033c` matches files that are exactly 1033 bytes; the `c` suffix
  means the number is measured in bytes
- `! -executable` negates the executable test, keeping only files that do
  **not** have the executable permission set

Combining all three filters in one command narrowed thousands of possible
files down to exactly one match, with no need to inspect any file by hand
or know its name in advance.

## Result
Password for bandit6: `Bmnnvf82KzQlfxgAI2d1zYbr1u9pr3E3`

## Lesson
`find` filters can be stacked, every condition added narrows the result
set further (logical AND by default). When a task gives you multiple
specific properties to match, encode every one of them into a single
`find` command rather than filtering manually in separate passes.
