*This activity has been created as part of the 42 curriculum by pmisztal.*

# get_next_line

## Description

`char *get_next_line(int fd);` returns the next line read from a file descriptor (with its `\n`), or `NULL` when there is nothing left to read or an error occurs. It works with files and standard input, for any `BUFFER_SIZE`.

## Instructions

```bash
cc -Wall -Wextra -Werror -D BUFFER_SIZE=42 get_next_line.c get_next_line_utils.c main.c
```

Without `-D BUFFER_SIZE`, the default is 42. Each returned line must be freed by the caller.

## Algorithm

`read()` reads `BUFFER_SIZE` bytes, not one line, so it can read past the end of a line. The extra characters are kept in a **`static char *stash`** for the next call.

Each call:
1. **`ft_fill`**: reads and appends to the stash until it contains a `\n` or `read` returns 0.
2. **`ft_getline`**: copies the stash up to the `\n` included. If the stash is empty, the file is finished: `get_next_line` frees it, sets it to `NULL` and returns `NULL`.
3. **`ft_stash_clear`**: keeps only what comes after the `\n`.

Why: it reads as little as possible (it stops at the first `\n`), works with any `BUFFER_SIZE`, and every error path (`read` returns -1, failed `malloc`) frees everything and returns `NULL`.

## Resources

- peer to peer :>
- youtube
- Koor

**Use of AI**: Claude was used for tutoring, helping me understand new notions, translating that README from french to english.
