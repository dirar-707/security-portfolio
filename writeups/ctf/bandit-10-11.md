# Bandit Level 10 → 11

## Objective
The password for level 11 is stored in `data.txt`, encoded in base64.

## Recon
Connected via SSH and inspected the file:

```bash
ssh bandit10@bandit.labs.overthewire.org -p 2220
cat data.txt
```

The content was a block of text using only letters, digits, `+`, `/`,
and trailing `=` padding, the characteristic signature of base64 encoding,
not actual encryption.

## Exploitation
Decoded the file directly using the `base64` utility:

```bash
base64 -d data.txt
```

Breaking this down:
- `base64` by default **encodes** input, turning arbitrary data into
  text using only 64 safe, printable characters, so it can travel
  through things like email or URLs that don't handle raw binary well
- `-d` reverses that, **decoding** base64 text back into its original
  form
- Since `data.txt` already contained the encoded text, running it
  through `-d` reconstructed the original plain-text content directly,
  no encryption or password was involved in the encoding itself, only a
  reversible text transformation

## Result
Password for bandit11: `JQttfApK4SeyHwDlI9SXGR50qclOAil1`

## Lesson
Base64 is not encryption, it's a reversible encoding scheme, and it has
a recognizable visual signature: only `A-Z`, `a-z`, `0-9`, `+`, `/`, with
`=` padding, and a total length that's always a multiple of 4. Spotting
that pattern on sight, rather than guessing, is what tells you `base64
-d` is the right tool before trying anything else.
