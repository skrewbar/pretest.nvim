**English** | [한국어](ko/usage.md)

# Usage

This page follows a typical workflow: opening the UI, entering testcases, running, reading verdicts, and where pretest keeps its files. For the full list of commands and keys, see [Commands](commands.md).

## Opening the UI

Open a source file whose filetype is configured under [`languages`](configuration.md#languages) (`c`, `cpp`, `python`, and `java` by default) and open the UI with `:Pretest`, or `<leader>j` if you registered the keymap.

pretest loads the `.prob` file for that source, or creates an empty problem named `Local: <filename>` if there is none, then opens the UI and puts the cursor in the header. Running `:Pretest` again from the UI jumps back to the source; in the floating layout, which covers the source, it closes the UI instead. Pressing `q` inside a pretest window or running `:q` in one of them also closes the whole UI. Closing the UI does not discard anything: results and edits stay attached to the source file for the rest of the Neovim session.

`:Pretest toggle_layout` switches between the sidebar and floating layout at any time. Press `?` in any pretest window to list the UI keys.

## Layout

The sidebar layout (default, on the right) stacks the sections below vertically. The floating layout shows the same sections as a column of floating windows in the center of the screen.

```text
┌ Pretest ─────────────────────────────┐
│ Local: main                          │  problem name
│ TL 3000ms │ ML 1024MB                │  time | memory limit
│ ──────────────────────────────────── │
│ Testcases 1/3                        │  accepted / total
│  1  AC      12ms                     │
│  2  WA       9ms                     │
│ [3] RE      15ms  SIGSEGV            │  the selected case is marked with brackets, e.g. [n]
├ Input ───────────────────────────────┤
│ 3                                    │  input / editable
│ 1 2 3                                │
├ Expected ────────────────────────────┤
│ 6                                    │  expected output / editable
├ Output ──────────────────────────────┤
│ 6                                    │  stdout of the current case
├ Runtime Error ───────────────────────┤
│ segmentation fault (SIGSEGV)         │  only when the current verdict is RE
├ Stderr ──────────────────────────────┤  only when stderr is non-empty
│ ...                                  │
└──────────────────────────────────────┘
```

- The **header** lists every testcase with its verdict, run time, and, for `RE`/`MLE`, a short reason. Moving the cursor onto a case line selects that case.
- `<C-n>`/`<C-p>` also select cases.
- **Input** / **Expected** are editable buffers (`filetype=pretest`).
- Completely empty lines are shown as `󰘌` ([`empty_line_marker`](configuration.md#empty_line_marker)), tabs as `>`, and trailing spaces as `-`.
- **Output** shows exactly what the program printed to stdout for the current case.
- **Runtime Error** appears only when the verdict is `RE` and explains the cause: a signal name, exit code, or a hint parsed from stderr (`ZeroDivisionError`, `AddressSanitizer`, assertion messages, …).
- **Stderr** appears only when there is something to show: the program's stderr, or the compiler output on `CE`.

`<Tab>` / `<S-Tab>` cycle focus through the visible sections in Normal and Insert mode.

## Testcases

### Adding and editing

Add a testcase with `<C-a>` in any pretest window (Normal or Insert mode), `a` in the header, or `:Pretest add`. The cursor moves to the new case's **Input**, still in Insert mode if you were typing, so you can press `<C-a>` right after filling in Expected and keep going.

Edits to Input/Expected are written to the `.prob` file:

- on `:w` in a pretest window
- before switching to another case, before running testcases, when the UI closes, and when Neovim exits

Leading and trailing blank lines are stored exactly as typed. They do not affect judging, because trailing whitespace is ignored during comparison (see [Verdicts](#verdicts)).

### Navigating

| Action | How |
|--------|-----|
| Next / previous case | `<C-n>` / `<C-p>` in the pretest UI (Normal/Insert mode) |
| Jump to case *n* | `:Pretest edit n`, or move the cursor onto line *n* in the header |
| Focus the UI on the current case | `:Pretest edit` |
| Jump between the source and the UI | `:Pretest` (`<leader>j` with the suggested keymap) |

### Deleting

In the header, `dd` removes the current case and `{count}d` removes the case with that number (e.g. `3d` removes case 3). `:Pretest delete` and `:Pretest delete 3` also remove cases, and `:Pretest delete 2 4` or `:Pretest delete all` removes several cases at once. pretest asks for confirmation before deleting, and a run in progress is stopped first.

### Copying and pasting

In the header, `yy` copies the current case and `{count}y` copies case `{count}` into a register. `p` pastes the cases stored in the register after the current case, then selects the first pasted case. `:Pretest copy` and `:Pretest paste` do the same.

`"ayy` / `:Pretest copy all "a` copy into register `a`, and `"ap` / `:Pretest paste "a` paste from register `a`. Without a register, the one chosen by `'clipboard'` is used.

### Name and limits

The header is read-only, so you must change it with commands.

```vim
:Pretest edit_name     " problem name shown in the header
:Pretest edit_limits   " time limit in ms, then memory limit in MB (0 disables MLE)
```

New local problems are set from `default_time_limit` and `default_memory_limit`. Problems received from Competitive Companion carry the judge's limits.

## Running

| Command | UI key | Action |
|---------|--------|--------|
| `:Pretest run` | `<S-CR>` | Compile, then run every testcase |
| `:Pretest run 1 3` | | Compile, then run cases 1 and 3 |
| `:Pretest run_current` | `<CR>` | Compile, then run the current case |
| `:Pretest run_no_compile [n...]` | `g<S-CR>` | Skip compilation and run all (or the given) cases with the existing binary |
| `:Pretest run_current_no_compile` | `g<CR>` | Skip compilation and run the current case |
| `:Pretest stop` | `<C-c>` / `s` | Stop the running compile or execution |

Selected cases become `Pending`, the header shows `Compiling` while the compiler runs, then each case runs in order and its verdict fills in as it finishes.

Processes run with the source file's directory as the working directory, receive the case input on stdin, and are killed when they exceed the time limit. Compiled languages write their binary to the artifact directory (see [Where files are stored](#where-files-are-stored)).

The `no_compile` commands reuse the last successful build.

## Verdicts

| Verdict | Meaning |
|---------|---------|
| `AC` | Output matches Expected |
| `WA` | Output differs from Expected |
| `TLE` | Killed after `timeLimit` ms |
| `MLE` | Peak memory exceeded `memoryLimit` MB (checked after the process exits; the reason column shows the peak, e.g. `MLE 21MB`) |
| `RE` | Exited with a non-zero code or was terminated by a signal. The reason column shows `SIGSEGV`, `exit 1`, `ZeroDivisionError`, … |
| `CE` | Compilation failed. Compiler output is shown in **Stderr** |
| `Stopped` | Interrupted by `:Pretest stop` / `<C-c>` / `s` |
| `Pending` / `Running` | Waiting / in progress |

Output is normalized before comparison:

- trailing whitespace is removed from each line
- trailing empty lines are removed
- `\r\n` is converted to `\n`

**Memory** is judged by the peak RSS measured by OS tools. Set the memory limit to `0` to turn it off.

**Runtime errors** show the signal (`SIGSEGV`, `SIGABRT`, `SIGFPE`, …) or, when the process exited normally with a non-zero code, a hint parsed from stderr: sanitizer reports (`ASan`, `UBSan`), `Assertion failed`, or the last `Error:` / `Exception:` line (Python, Java). On Windows, NTSTATUS codes such as `ACCESS_VIOLATION` and `STACK_OVERFLOW` are recognized.

## Switching files

The UI follows the buffer you are editing. Moving to another supported source file switches the UI to that file's problem; results computed for the previous file are kept and restored when you come back. Moving to a regular file whose filetype is not configured (a Markdown note, a `.txt` input file, …) closes the UI. Special buffers such as terminals, help pages, file explorers, and floating windows are ignored, so the UI stays open while you use them.

## Renaming or moving the source

`.prob` files and binaries are named after the source's absolute path, so renaming a file outside pretest disconnects it from its testcases. Use these instead:

```vim
:Pretest rename b.cpp          " relative to the source's directory
:Pretest move solutions/       " relative to Neovim's cwd; a directory keeps the file name
:Pretest move ../round2/b.cpp
```

Both commands save the buffer if needed, rename the file on disk and the buffer, and move the `.prob` file and compiled binary to the new name. They do nothing if the destination file already exists or if the new extension is not a supported language. If only a `.prob` exists there, without a source file, that `.prob` is overwritten.

Both complete file paths with `<Tab>`.

## Where files are stored

Everything pretest writes goes into one *artifact directory* per source file:

| `save_dir` | Artifact directory | `.prob` file | Binary (compiled languages) |
|------------|-------------------|--------------|-----------------------------|
| unset (default) | `{src_dir}/.pretest/` | `.{basename}_{md5}.prob` | `{stem}.out` |
| set | `{save_dir}/` | `.{basename}_{md5}.prob` | `{stem}_{md5[1:8]}.out` |

`{basename}` is the file name including the extension (`main.cpp`), `{stem}` is the name without it (`main`), and `{md5}` is the MD5 of the source's absolute path.

`.prob` files are compatible with CPH, so you can migrate by renaming a `.cph` folder to `.pretest`.
