---
name: wclip
description: Use whenever something should land on the user's Windows clipboard from this Linux shell — "copy to clipboard", "clipb", "copy the mail", "give me the script for the server" — and whenever a PowerShell script has to be handed to a Windows host the user reaches only by RDP (no SSH, no file share). Covers plain text, Outlook-ready HTML mail, and `wclip --ps-file`, which copies one self-extracting PowerShell line (gzip + base64) that recreates the script when pasted. Requires the `wclip` client from freaxnx01/tool-wclip; clip.exe, pbcopy, wl-copy and xclip are not the route here.
---

# wclip — the Windows clipboard from a remote Linux shell

`wclip` ([freaxnx01/tool-wclip](https://github.com/freaxnx01/tool-wclip)) sends text to a small
receiver on the user's Windows 11 box through an SSH reverse tunnel that the Windows box keeps open
(or directly under WSL2 mirrored networking). Whenever a command, skill or the user says "copy to the
clipboard", use `wclip`.

First call in a session, or after an error: `wclip --check`. If `wclip` is not installed, say so and
point to the tool's README (`windows/Install-Wclip.ps1 -SshHost <host> -InstallClient`) instead of
falling back to OSC 52 or other clipboard tools.

## Modes

- **Plain text:** `… | wclip` or `wclip file.txt`.

- **Outlook-ready HTML:** `wclip --html mail.html`. Pastes formatted into Outlook/Word, with a
  plain-text fallback. Files ending in `.html`/`.htm` default to `--html`.

- **Script for a Windows host:** `wclip --ps-file FILE [--name NAME]`. See below.

Put the source file in the session scratchpad (or the OS temp dir), not in the repo.

## Outlook HTML that pastes cleanly

Outlook renders pasted HTML with Word's engine, which does not reliably keep block margins: a
`margin:0 0 11pt 0` on every `<p>` pasted with no blank lines between the sections. So:

- Separate sections with a **real empty paragraph**, `<p style="margin:0">&nbsp;</p>`, and give every
  `<p>`, `<ol>` and `<ul>` `style="margin:0"`, so spacing never doubles where margins are kept.
  Put one after the greeting, between paragraphs, after each list and before the sign-off, but not
  between a heading and its list.

- Write non-ASCII characters as **named entities** (`&auml;`, `&ouml;`, `&uuml;`, `&eacute;`,
  `&bdquo;`/`&ldquo;`). Raw UTF-8 can come out mangled.

- Keep styling inline and simple: a `font-family`/`font-size` on `<body>`, `<b>`, `<code>`,
  lists. No `<style>` blocks, no external CSS.

## `--ps-file`: hand a script to an RDP-only Windows host

The default for any PowerShell script the user runs on a Windows host they reach only by RDP
(or on their own Windows box). Don't paste the script as text or name a Linux path instead.

What it does: gzips the file, base64-encodes it and copies **one PowerShell line** that decodes it
with .NET's `GZipStream` and writes it into the current directory, then prints
`saved <path> (<n> bytes)`. `.ps1/.psm1/.psd1` are written with a UTF-8 BOM, so Windows PowerShell
5.1 reads umlauts correctly. Works on 5.1 and 7, nothing to install on the target.

Tell the user, as numbered steps:

1. `cd` to the target folder in a PowerShell window on the Windows host.
2. Paste the copied line and press Enter.
3. Run the script, e.g. `powershell -NoProfile -ExecutionPolicy Bypass -File .\Script.ps1`.

Notes:

- The line is about half the script's size. Above ~8000 characters (`WCLIP_PS_WARN`) `wclip`
  warns that pasting may be slow; split very large scripts or send them as files instead.

- `--name` sets the file name on the target (letters, digits, `.`, `_`, `-` only).

- Scripts for Windows hosts the user does not control should target Windows PowerShell 5.1
  (no `??`, ternaries, `&&` chains, `$IsWindows`).

## When it fails

- **"no receiver":** the Windows side is not reachable (box off, not on the VPN, tunnel down).
  Tell the user once and print the content (or, for `--ps-file`, the line `wclip` printed)
  instead. Don't retry in a loop.

- **Token rejected:** the token on this host (`~/.config/wclip/token`) no longer matches the
  receiver's; re-run the installer with `-InstallClient`.

If you run into blockers, find a solution and update this skill for the future.
