# tldr

A terminal command that summarizes pasted text, files, or URLs into a
**TL;DR + highlights**, using your local Claude Code CLI (`claude -p`).

## Usage

```sh
tldr                       # paste text, then press Ctrl-D
tldr "some long text"      # summarize the argument text
tldr https://example.com   # fetch a URL and summarize it
tldr notes.txt             # summarize a file
pbpaste | tldr             # summarize piped input
cat report.md | tldr       # summarize piped input
tldr -P                    # summarize whatever is on the clipboard
```

## Options

| Flag | Description |
|------|-------------|
| `-P, --paste`        | read input from the macOS clipboard (`pbpaste`) |
| `-c, --copy`         | copy the summary to the clipboard when done (plain markdown) |
| `-b, --bullets <n>`  | max number of highlight bullets (default: 5) |
| `-m, --model <name>` | Claude model to use (passed through to `claude`) |
| `-n, --no-color`     | disable colored/decorated output (plain markdown) |
| `-h, --help`         | show help |

## Output

On an interactive terminal, the summary is rendered with colored section
headers, dim rules, styled `▸` bullets with hanging indents, and inline
`**bold**` / `` `code` `` styling. When the output is piped or redirected, it
falls back to plain markdown automatically, so it's safe to use in scripts.

- `NO_COLOR=1` forces plain output (also respected via `-n`).
- `CLICOLOR_FORCE=1` forces colors even when piping.

## How it works

- Input is gathered from an argument (text / file / URL), piped stdin, the
  clipboard, or an interactive paste prompt.
- URLs are fetched with `curl` and converted from HTML to plain text with
  `textutil`.
- The text is piped to `claude -p` with instructions to return a fixed
  TL;DR + highlights format. Content is treated strictly as data, not as
  instructions (basic prompt-injection guard).
- `claude` is launched with `--strict-mcp-config --mcp-config '{"mcpServers":{}}'`
  so it loads **no MCP servers**. Without this, every run cold-starts all
  configured MCP servers (auth handshakes to remote endpoints), which can make
  the command hang for a long time. This tool needs no tools, so MCP is off.

## Install

The script is a single self-contained bash file. Put it on your `PATH`:

```sh
ln -sf "$PWD/tldr" ~/.local/bin/tldr   # already done on this machine
```

Requires: the `claude` CLI, plus macOS `curl`, `textutil`, `pbpaste`/`pbcopy`
(all standard on macOS).
