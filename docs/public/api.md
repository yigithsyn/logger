# C API

Include the public header:

```c
#include <logger.h>

int main(void)
{
    logger_info("Listening on port %d", 8080);
    return 0;
}
```

Link the program against `logger`.

## Levels

```c
typedef enum {
    LOGGER_LEVEL_DEBUG = 0,
    LOGGER_LEVEL_LOG,
    LOGGER_LEVEL_INFO,
    LOGGER_LEVEL_WARN,
    LOGGER_LEVEL_ERROR
} logger_level;
```

The named levels are:

| Level | Function |
| --- | --- |
| Debug | `logger_debug` |
| Log | `logger_log` |
| Info | `logger_info` |
| Warning | `logger_warn` |
| Error | `logger_error` |

Use `logger_write(level, format, ...)` to choose a level dynamically.

## Configuration

```c
int logger_set_output(FILE *output);
void logger_set_color(int enabled);
void logger_set_timestamp(int enabled);
```

`logger_set_output()` selects the process-wide output stream. It rejects
`NULL`; the default is `stdout`. The caller owns the stream and must keep it
open while logger uses it.

`logger_set_color()` enables or disables ANSI color sequences. A nonzero value
enables color; zero disables it. Color is enabled by default.

`logger_set_timestamp()` enables or disables UTC timestamps in ISO 8601
format. A nonzero value enables timestamps; zero disables it. Timestamps are
enabled by default.

Configuration changes apply to subsequent log calls in the current process.

## Writing messages

```c
int logger_write(logger_level level, const char *format, ...);
int logger_debug(const char *format, ...);
int logger_log(const char *format, ...);
int logger_info(const char *format, ...);
int logger_warn(const char *format, ...);
int logger_error(const char *format, ...);
```

The level-specific functions and `logger_write()` accept `printf`-style format
strings. They return `0` on success and `-1` for an invalid level, a `NULL`
format string, time-generation failure, or output failure. Each successful call
appends a newline and flushes the selected output stream.

The default text format is:

```text
[LEVEL] YYYY-MM-DDTHH:MM:SSZ message
```

With timestamps disabled, the format is `[LEVEL] message`. With color enabled,
the level label is wrapped in ANSI color sequences.

Example:

```c
logger_set_color(0);
logger_set_timestamp(1);

logger_warn("Retrying %s", "connection");
logger_error("Request %lu failed", 42UL);
```
