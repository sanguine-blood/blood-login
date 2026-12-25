# blood-login

OAuth login for command-line programs: signs in through the browser or with a device code, keeps the token in a private file, and attaches it to requests, refreshed when needed. The package and its namespace are called `login`. Pure Blood, no FFI. `blood guide` explains the language.

## Commands

```sh
scripts/gates.sh            # all of these and the checks of its own
blood check
blood lint
bandage
blood test                  # also with --release, --asan and --tsan
```

A change is finished when `scripts/gates.sh` passes. `blood check` does not lower code, so it misses what `blood test` finds. `PATH` needs `$HOME/.blood/bin` and `$HOME/.local/bin`.

## Invariants

- Tokens, codes, verifiers and client secrets never appear in `Show`, in errors, in the prompt or on the listener's pages.
- Only a `GET` for the redirect path with the listener's own address in `Host` and the right `state` can end the wait for the browser. Everything else gets an error page and changes nothing.
- One refresh at a time for each account, across tasks and processes. Once begun it runs to its end and is stored, even if its caller was cancelled, because the server may have thrown the old refresh token away already.
- No lock on the file is held during a request. Signing in or out during a refresh wins over the refresh.
- The file has mode 0600 and is always whole. A damaged one is an error with its path and is never overwritten. Members that this version does not know survive.
- `Authorized` sends a token to the origins it was given and to no other.
- Files stay under 600 lines. Prose and comments are never wrapped by hand.
- No symbolic links in the repository. Blood neither loads nor fetches a package that has one, which is why `CLAUDE.md` is a file that imports this one.
- Tests need no network but loopback, and wait for events, never for a time.

## While it is being built

This section goes when the library is finished. The rest of this file is then brought up to date with the code, in the shape of `AGENTS.md` in `/Users/steve/dev/blood-work/handoff/refs/blood-curl`.

- The job is in `/Users/steve/dev/blood-work/handoff/blood-login.md`, and the specification in `/Users/steve/dev/blood-work/handoff/specs/blood-login.md` decides. Read both whole before the first line of code, and again after a break or when your context was shortened.
- Write only here, in `/Users/steve/dev/blood-work/login-work`, and at the end the report `/Users/steve/dev/blood-work/handoff/reports/blood-login.md`. Everything else on this computer is read-only.
- Commit locally on the branch `build`. No push, no GitHub repository, no release, no ssh, no real accounts, no other model or agent service.
- Delete with `trash`, never `rm`. Stop only processes that you started, by their id.
- Put `bash /Users/steve/dev/blood-work/heavy.sh` in front of every command that keeps more than one core busy for more than a few seconds. Other agents share this Mac.
- Test first, and see each test fail. Never weaken a test or a check to make something pass.
- Look up Blood's syntax and standard library with `blood guide <topic>`, `blood map --sig` and `blood show SYM`. The language is too young to know from memory.
