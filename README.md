> **Moved.** This guard is now `mirror` in [appsec-gates](https://github.com/Unskilled0ne/appsec-gates), alongside the other application-security guards and an AST scanner. This repository is archived.

# mirror

**Login and reset responses that don't reveal whether an account exists — user enumeration proven blocked both ways in CI.**

Account enumeration (CWE-204) is subtle: a login that says "no such user" for one
email and "wrong password" for another — or a reset that says "sent" vs "no
account" — lets an attacker harvest which emails are registered, the groundwork
for targeted phishing and credential stuffing. `mirror` shows the naive flow
**leaking existence**, then shows uniform responses closing it — on every push.

```
login_unsafe(unknown user)  vs  login_unsafe(known user, wrong pw)  ─► different messages  → ENUMERABLE (the risk)
login_safe(  unknown user)  ==  login_safe(  known user, wrong pw)  ─► "Invalid email or password."  → UNIFORM
reset_unsafe(known) vs reset_unsafe(unknown)                         ─► different            → ENUMERABLE
reset_safe(  known) == reset_safe(  unknown)                         ─► "If an account exists…"  → UNIFORM
login_safe(  correct credentials)                                    ─► "Welcome back!"      → OK
```

## How it works

[`mirror.py`](mirror.py):

- **`login_response_safe`** — returns one message (`Invalid email or password.`)
  for *every* failure, whether the user is unknown or the password is wrong;
  success only when both hold.
- **`reset_response_safe`** — always returns the same acknowledgement (`If an
  account exists for that email, a reset link has been sent.`), so the response
  is identical for registered and unregistered emails.
- **`*_unsafe`** — the existence-revealing versions, included only to demonstrate
  the enumeration in the tests.

## Run it

Requires Docker.

```bash
bash tests/run_enum.sh
```

Expected tail:

```
 mirror user enumeration: 6 passed, 0 failed
```

## Layout

```
mirror.py            login_response_safe + reset_response_safe (uniform) + *_unsafe (the demo)
tests/test_mirror.py the two-way proof (naive reveals existence, safe is identical; correct login succeeds)
tests/run_enum.sh    runs it in a pinned Python image
.github/workflows/   CI: the user-enumeration proof + shellcheck
```

## Limits (what this does and does not prove)

- **The response body is one channel; timing and status are others.** If the
  "wrong password" path runs the slow password hash and the "no such user" path
  returns instantly, timing still enumerates. Do the same work (hash a dummy
  password) and return the same status code regardless.
- **Registration and other flows leak too.** "Email already in use" on sign-up is
  the same disclosure; handle it with a verification email rather than a direct
  "exists" message. Apply the uniform-response rule everywhere an email is an
  input.
- **Uniformity is not rate limiting.** It stops *distinguishing* accounts, not
  bulk guessing; pair with throttling and lockout (see the companion `weir`
  repo).
- **`*_unsafe` helpers are a teaching device** that must never ship.

## License

MIT — see [LICENSE](LICENSE).
