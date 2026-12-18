# Project rules for Claude

## What this is

EasyTorHiddenServicePython runs a simple Python web server that serves the files in the `web`
directory, meant to be published as a Tor hidden service. There is no package and no build step.
`Readme.md` is the setup guide.

- `server.py`: changes into `web` and starts `python -m http.server 8000`.
- `startTor.sh`, `stopTor.sh`, `restartTor.sh`, `statusTor.sh`: thin wrappers around the system Tor
  service. `install.sh` installs the pip requirements, `run.sh` starts `server.py`.
- `web/`: the served document root, `web/example.txt` is a placeholder.
- `requirements.txt` pins `Flask` and `stem`.

## Running it

```bash
pip3 install -r requirements.txt
python3 server.py
```

The Tor side (the `HiddenServiceDir` and `HiddenServicePort` entries in `torrc`) is configured on the
host, as `Readme.md` describes, not from this repository.

## Releasing

1. Make the change.
2. Add an entry at the top of `Changelog.md` in the existing format:
   `* **Version 1.0.3.0 (2026-12-18)** : Short description.`
3. Commit that.
4. Tag the commit with the plain version number, no `v` prefix (`1.0.3`, `1.0.2`, ...). The existing
   tags are lightweight tags, create new ones the same way.
5. Push the commits and the tag.

## Git

- **Never amend a commit.** No `git commit --amend`, not for a typo in the message, not to add a
  forgotten file, not even when the commit is still local. Write a follow-up commit instead. The
  release tags sit on exact commits, so rewriting history moves the ground under a tag. Keep the
  history append-only.

## Writing style

- Commit messages are written **in English only**: short, precise subject line, explanatory body
  when needed.
- Code comments and comments in project or configuration files are **English**, regardless of the
  language used in the conversation.
- **No em dashes or en dashes**, neither in prose, commit messages, code comments nor documentation.
  Use a regular hyphen, comma, colon, parentheses or a separate sentence.
- German texts (documentation, chat replies) always use real umlauts and ß, never ASCII
  transliterations such as `ae`, `oe`, `ue` or `ss`. Identifiers, file names and configuration keys
  stay unchanged where umlauts are technically undesirable.
