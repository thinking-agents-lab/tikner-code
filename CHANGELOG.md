# Changelog

## 0.0.2

- Added `/pr` (`/mr` on GitLab): commits the files Tikner wrote on a branch of their own, pushes it and opens the pull or merge request, after asking once. Works with GitHub, GitLab and a company's own GitLab or GitHub Enterprise Server
- Added `/commit` and `/push`, to do one step at a time
- Added `/pipeline`: follows the branch's pipeline live; when a job fails, Tikner reads its log, says why and proposes a correction
- Added `tikner -p "..." --pr --watch`: writes the files, opens the pull request and follows its pipeline from a script, with the request and the pipeline in the JSON result
- Added `tikner connect github` and `tikner connect gitlab`, which check a token (its scopes and the repository's access) and keep it, and `tikner disconnect`, which forgets it
- Added `tikner login`: checks your Tikner key with Tikner's proxy (`https://api.thinkingagentslab.com`) and keeps it; `/login` and `/logout` do the same in a conversation, and a first `tikner` starts with it. In CI, set `THINKING_AGENTS_LAB_API_KEY`
- Added the real cost and tokens of the run to the JSON result
- Added clear messages for an expired, blocked or spent key
- Changed publishing to use your own git: your name, your signature, your hooks. Tikner never pushes to the main branch, never forces a push, never commits a file it did not write, and never commits files that failed validation or hold a secret
- Changed `/commit`, `/push`, `/pr`, `/mr`, `/pipeline`, `/login` and `/logout` to Tikner's own commands: a team command with one of these names (such as `.tikner/commands/pr.md`) needs another name to be used in a conversation
- Fixed Tikner not seeing, in a conversation, the files written since it started
- Fixed an answer in the terminal telling you to open an issue
- Fixed `tikner login --with-key` crashing when the key was piped from Windows PowerShell
- Fixed a warning with an internal path when a key was piped to `tikner login` without `--with-key` on Linux and macOS

## 0.0.1
