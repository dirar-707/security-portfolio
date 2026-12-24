# Bandit Level 8 → 9

## Objective
The password for level 9 is the one line in `data.txt` that occurs
exactly once, every other line in the file is duplicated at least once.

## Recon
Connected via SSH and checked the file:

```bash
ssh bandit8@bandit.labs.overthewire.org -p 2220
wc -l data.txt
```

The file contained hundreds of lines, far too many to compare by eye.

## Exploitation
Used `sort` followed by `uniq -u` to isolate the one line with no
duplicate:

```bash
sort data.txt | uniq -u
```

Breaking this down:
- `sort data.txt` sorts every line alphabetically. This is a required
  first step, `uniq` only detects duplicates that sit directly next to
  each other, so identical lines need to be sorted adjacent first
- `uniq -u` reads the sorted output and prints only the lines that have
  **no** duplicate anywhere next to them; any line that repeats, even
  once, is dropped entirely, not just reduced to one copy

Since this file was constructed so that only one line is genuinely
unique, the rest all paired off and were discarded, leaving exactly one
line: the password.

## Result
Password for bandit9: `B0s2khmbT9u0geKuOoVGW3JZKhndE3BG`

## Lesson
`uniq -u` is stricter than it first appears, it doesn't collapse
duplicates down to one copy like plain `uniq` does, it removes every
line that has any duplicate at all. It only isolates a single result
when a file is specifically built so that exactly one line has no
match, worth confirming with `sort data.txt | uniq -c | sort -n` if the
result ever looks larger than expected, that shows every line's count,
smallest first, which exposes whether the "duplicates" assumption
actually holds for a given file.
