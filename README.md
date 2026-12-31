# gololcat

A minimal Go CLI that reads text from standard input and prints it with rainbow colors using 24-bit ANSI escape codes.

## Requirements

- Go 1.26.5 or later

## Build

```sh
go build -o gololcat .
```

## Usage

`gololcat` reads input from a pipe:

```sh
fortune | ./gololcat
```

```sh
echo "Hello, world!" | ./gololcat
```

If run directly without piped input, it prints a usage message and exits.

## How It Works

Each rune read from `stdin` is colored using sine-wave phase offsets for red, green, and blue (`\033[38;2;R;G;Bm`), creating a smooth rainbow gradient across the output.

## Credits

This project is based on the [Go Tutorial: Build a `lolcat` clone](https://flaviocopes.com/go-tutorial-lolcat/) by Flavio Copes.
