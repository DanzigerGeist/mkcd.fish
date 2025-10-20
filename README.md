# mkcd.fish

`mkcd` is a simple helper that creates a directory (respecting any options you pass to `mkdir`) and immediately enters it. This repository packages the function as a Fisher-compatible plugin.

## Installation

Install with [Fisher](https://github.com/jorgebucaran/fisher) by pointing it at this repository:

```fish
fisher install DanzigerGeist/mkcd.fish
```

Alternatively, from a local checkout you can run:

```fish
fisher install /path/to/mkcd.fish
```

## Usage

```fish
mkcd new-project
```

Any options supported by `mkdir` can be passed through to `mkcd`:

```fish
mkcd -p src/components/button
```

If the directory already exists or the target cannot be determined, the function prints an error message and exits with a non-zero status.
