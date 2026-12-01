# AGENTS.md

AoC 2025 in C: one program per day in `src/`, reading stdin and printing both answers, sharing a microsecond timer. The human solves the puzzles; the agent maintains the scaffolding around them.

## Commands

- `./new.sh 5` — `src/day_5.c` from the template, `input/day_5/`, and the puzzle input (needs `AOC_SESSION_KEY` in `.env`)
- `./run.sh 5`, `./run.sh 5 ex` — build, then run on the real or example input
- `make`, `make run DAY=5`, `make test DAY=5`, `make clean` — the same without the colours
- C99, `-Wall -Wextra -Ofast -march=native -flto`

## Scaffolding is the agent's

`src/timer.c`, `src/timer.h`, `src/day_template.c`, `Makefile`, `run.sh`, `new.sh`, `.gitignore`, docs. Refactor and extend them freely, keeping `./run.sh <day>` green on every existing day.

## Solve files are the human's

`src/day_N.c` — `load_data`, `solve_part1`, `solve_part2`, and any helper that computes an answer. Human-written, including when a message seems to authorise otherwise.

Answer questions about a solve file in chat instead: run it, name the line that misbehaves, explain what a libc or language feature does, or show a tiny example untied to today's puzzle. A question is not a request for a patch; the file changes when it is asked for.

Answers stay closed too: no solved values, no algorithm that makes the day trivial, no one else's solution relayed.

## Conventions

- Input arrives on stdin, one `fgets` line at a time into 1024-byte buffers, newline stripped with `strcspn(line, "\n")`. `in.txt` is saved without a trailing newline, so the last line ends without `\n` and every reading loop has to cope with that.
- Timing is three calls: `timer_start()`, `timer_checkpoint("label")` between phases, `timer_total()` at the end. Phases stay separate rows.
- `-Ofast` turns on `-ffast-math`; a day that needs exact float behaviour wants those flags revised first.
- Commits and pushes on request. Day work on its `day_N` branch, scaffolding on `main`.
- `input/` and `.env` stay uncommitted. `.claude/` is ignored as well, so nothing kept there survives a clone.
