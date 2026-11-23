# Command-line interface

The CMake build produces a `logger` executable. On Windows, it may be located
under `build\Release\logger.exe`; on a Unix-style build it is `build/logger`.

```text
logger [OPTIONS] [MESSAGE ...]
```

When message arguments are present, logger joins them with spaces and writes
one message:

```sh
logger --level warn "Retrying connection"
logger --no-color --no-timestamp --level info "Service ready"
```

When no message arguments are provided, logger reads one line at a time from
standard input and writes each line as a log message:

```sh
printf "Started\nReady\n" | logger --no-color
```

## Options

| Option | Meaning |
| --- | --- |
| `-l`, `--level LEVEL` | Set `debug`, `log`, `info`, `warn`, or `error` (default: `info`) |
| `--no-color` | Disable ANSI color |
| `--no-timestamp` | Disable timestamps |
| `-h`, `--help` | Show help |
| `--` | End option parsing and treat remaining arguments as message text |

The CLI writes successful output to stdout. Invalid levels and unknown options
return a nonzero exit code and print usage information to stderr.

Examples:

```sh
logger --help
logger --level debug "Debug details"
logger --level error "Request failed"
logger --no-color --no-timestamp "Plain output"
```
