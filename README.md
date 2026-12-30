# OverTheWire Bandit Walkthrough (Level 0 → Level 8)

Practical Linux command-line training for an Operating Systems course.

**Author:** Tarek Mahmoud

## Environment

Kali Linux running as a virtual machine, connected to the Bandit server over SSH:

```bash
ssh bandit0@bandit.labs.overthewire.org -p 2220
```

Every command after logging in runs on the Bandit server, not on the local machine. For each level, log in as that level's user (`bandit1`, `bandit2`, and so on).

> Passwords are intentionally left out, following the OverTheWire rules.

## Commands used

| Command | What it does |
|---|---|
| `ssh` | Opens an encrypted session on a remote machine |
| `ls -la` | Lists all files, including hidden ones, with details |
| `cd` | Changes the current directory |
| `cat` | Prints a file's content |
| `find` | Searches for files by size, owner, group and more |
| `grep` | Keeps only the lines that match a pattern |
| `\|` | Passes one command's output to the next |

## Levels

### Level 0 → 1: Reading a file

```bash
ls -la
cat readme
```

The password is in `readme`, in the home directory.

### Level 1 → 2: A file named `-`

```bash
cat ./-
```

A lone `-` is read as standard input. Adding `./` makes `cat` treat it as a file.

### Level 2 → 3: Spaces in a file name

```bash
cat "./--spaces in this filename--"
```

Quotes keep the name as one argument, and `./` stops the leading `--` from being read as an option.

### Level 3 → 4: Hidden files

```bash
cd inhere/
ls -la
cat ...Hiding-From-You
```

Files starting with a dot are hidden from a plain `ls`.

### Level 4 → 5: The only readable file

```bash
cd inhere/
cat ./-file0*
```

`*` matches all ten files, and the password shows up among the binary output. A cleaner way is `file ./-file0*`, then `cat` only the text file.

### Level 5 → 6: Searching by size

```bash
find -size 1033c
cat ./inhere/maybehere07/.file2
```

The target is human-readable, 1033 bytes and not executable. Searching by size alone was enough to find it.

### Level 6 → 7: Searching the whole server

```bash
find / -user bandit7 -group bandit6 -size 33c 2>/dev/null
cat /var/lib/dpkg/info/bandit7.password
```

`2>/dev/null` hides the "Permission denied" messages.

### Level 7 → 8: Filtering text

```bash
cat data.txt | grep "millionth"
```

`grep` shows only the line containing `millionth`, with the password next to it.
