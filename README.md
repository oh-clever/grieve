# grieve

Review git diffs file-by-file with persistence. Full documentation is available in the [manpage](./resources/grieve.1).

## Installation

Add the `./bin` directory to your `PATH` environment variable. The manual can be installed by running the script [./bin/tools/install-manpage](./bin/tools/install-manpage) or you may copy it to your desired manpage directory yourself.

## Why?

Reviewing my own code is a pain in the ass. Reviewing other peoples' code is even more of a pain in the ass with the added complexity of having to go back and forth and remember what the hell I critiqued before. **grieve** aims to alleviate some of this pain.

My environment variable setup for **grieve** is as follows.

```bash
export GRIEVE_PAGER="vim +/^\\(diff\\|+\\|-\\) -R -"
export GRIEVE_NO_HUNKS=1
export GRIEVE_RELATIVE=1
```

This means that by default, I am only viewing the relative changes since the last approved commit, I am viewing the entire file at once with no hunking/context, and each file is opening in **vim** with a search for only the lines that matter in a diff.
