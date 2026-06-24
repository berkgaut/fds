# fds: A Self-contained Shell Organism

![Static Badge](https://img.shields.io/badge/LLM--generated_content-none-grey?style=flat-square&labelColor=blue)

A self-modifying quine, written in POSIX-compatible shell.

I wanted to give it a try, that's why.

## What it does

`fds` takes a shell script (a payload) and produces a new script (a wrap), compraising of `fds`, payload and, optionally, environment variables.

By default, the wrap sets the environment and executes the payload.

Invocation of form (`<wrap> fds [arguments]`) escape to control the wrapper (replace the payload, set/unset environment variables)

## Why

One day I discovered that when a bash script appends a line to itself, bash could eventually read in and execute this line (if it won't exit before). The idea of a shell script storing something in itself or modifying it's behaviour, resonated my halflife-long obsession with self-contained systems (Smalltalk images, for example). However, instead of relying on an undocumented bash peculiarity, I decided to write a self-modifying shell script working in any POSIX-compatible shell.

On a practical level I just wanted to get rid of separate configuration files in a certain pet project

## Examples

### Basic Usage

```sh
# create my-script with copy of my-payload as a payload
fds wrap my-source --output my-payload
```

```sh
# execute payload with three arguments
./my-script a 'b1 b2' c
```

```sh
# replace my-script
# new version would contain extra line export MY_VARIABLE=...
./my-script fds set MY_VARIABLE ">>'wow'<<"
```

```sh
# replace my-script
# new version would omit export MY_VARIABLE=...
# NOTE: this does not insert unset command, so MY_VARIABLE could be set by the executing shell
./my-script fds unset MY_VARIABLE
```

### URL Sources

```sh
# download payload using curl and wrap it 
fds wrap --output my-script --url "https://raw.githubusercontent.com/-some-user-/-some-repo-/refs/heads/main/-some-payload"
```

When wrapping a source, fds stores source location:

```sh
# Show payload metadata
./my-script fds show source
# output: FDS_SOURCE_TYPE=URL FDS_SOURCE=https://..... FDS_SOURCE_TIMESTAMP=1778057603
```

```sh
# Update payload from the same source
./my-script fds wrap --again
```

### Stdin source

```sh
# wrap a payload coming from stdin
fds wrap --output my-script - < my-payload
```

