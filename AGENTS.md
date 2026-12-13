# AGENTS.md: scoop-eightly

The Scoop bucket of Imogen Labs for Windows: `scoop bucket add eightly
https://github.com/imogenlabs/scoop-eightly`. It holds one manifest,
`bucket/eightly-agent.json`, for the Eight.ly agent. Public repo: nothing private goes
in any file here.

## Commands

There is no build, CI or test suite. The manifest must stay valid JSON; check it with
`python3 -m json.tool bucket/eightly-agent.json`. Installing it needs Scoop on Windows;
where that is not available, say "could not check", not "works".

## Rules

- A manifest change updates the version, the download URL and the `hash` together, from
  the release's published file. Never guess a hash.
- The URL points at a published release of `imogenlabs/eightly-agent`.
- Keep the README table in step with the manifests in `bucket/`.
- Write in plain words and American English. Keep addresses, logins and names of people
  out of every file.

## Branches and pull requests

- One change per branch and pull request, against `main`, as the merged pull requests
  here show. Use `type/KEY-short-slug` and title `type: KEY imperative subject`.
- No `Co-Authored-By` lines. Never push to `main` without the owner's yes.

## Forbidden outright

- Any recursive force delete, in any spelling.
- `git stash`, or any git command that throws away uncommitted work.

## Read when

| When you are about to...          | Read                      |
|-----------------------------------|---------------------------|
| Change what the bucket offers     | README.md                 |
| Change how the agent installs     | bucket/eightly-agent.json |
