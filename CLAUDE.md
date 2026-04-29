# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Build & Run

```sh
make          # compile list.c → ./list binary (uses clang -g)
./list        # run: executes test_list() then two BFS searches
make clean    # remove list, *.o, Makefile.dependencies
```

There is no separate test runner. All tests and demo runs are invoked directly from `main()` in `list.c`.

## Architecture

The entire project lives in a single file: `list.c`.

**Generic linked list** (`node` / `list` structs, lines 40–146): a singly-linked list where each node holds a `void *` element. Core operations: `list_init`, `add_element` (appends), `remove_element` (by pointer equality), `remove_first`, `remove_last`, `contains` (by `strcmp`), `list_copy`, `list_dump`.

**Important inconsistency**: `remove_element` compares elements by pointer (`==`), while `contains` compares by `strcmp`. This matters when working with heap-allocated strings that are not interned.

**Generic BFS** (`generic_search`, line 325): takes a start state, goal state, and a `successors` function pointer. It maintains an `open_list` of candidate *paths* (each path is itself a `list`), and a `closed_set` of visited positions. On success it prints the solution path via `format_slide`.

**Two problem domains** share the same BFS engine:
- **Water bucket puzzle** (`buckets_successors`): state is a two-digit string `"b1b2"` where b1 (capacity 5) and b2 (capacity 3) are single digits. Generates six successor states (pour b1→b2, pour b2→b1, fill b1, fill b2, empty b1, empty b2).
- **8-puzzle / slide puzzle** (`slide_successors`): state is a 9-character string representing a 3×3 grid; `'0'` is the blank tile. `possible_moves` encodes valid swaps for each grid index.

## Conventions

- Compiler is `clang -g`; the makefile does not pass `-Wall` by default (it is commented out).
- No header files; all declarations are in `list.c` with a single forward declaration for `buckets_successors`.
- Comments are a mix of English and French (original author's language).
- Memory is allocated with `malloc`/`strdup` and never freed (learning/demo code — no production memory management).
