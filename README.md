# sugip

Small JavaScript command that generates TOTP and HOTP one-time login codes from shared secrets in the terminal.

sugip - generate one-time login codes from secrets, in JavaScript

## Motivation

It is easy to assume this is solved. Two-factor login often uses one-time codes computed from a secret shared with the service, combined with either the current time or a counter. An authenticator app on a phone normally does this. That becomes awkward for test accounts, automated logins to staging systems, or when the phone is not at hand. Codes fail if the clock is wrong, the secret is mistyped, or the period, digit count or hash algorithm differ from the server's. Typing secrets into a website or command line risks leaking them. Command history and process listings are both places where a secret can be read.

## Running it

```sh
node otpgen.mjs -f sample-uris.txt
```

It reads base32 secrets or otpauth URIs from a file, environment or stdin and prints the current codes.

## What it catches

- Generates time-based and counter-based codes with six to eight digits using SHA-1, SHA-256 or SHA-512.
- Reads plain base32 secrets or otpauth URIs, including their digits, period and algorithm settings.
- Secrets come from a file, environment variable or standard input, never a command argument.
- Each time-based code is shown with the seconds remaining and any account label.

## Getting it

```sh
git clone https://github.com/gomyx/sugip
```

Single file, standard library only. Works on Node 20 or newer.

## Flags

| Option | Effect |
|---|---|
| `-f, --file PATH` | read secrets from a file |
| `--digits N` | 6, 7 or 8 |
| `--period N` | TOTP step seconds |
| `--algorithm NAME` | sha1, sha256 or sha512 |
| `--counter N` | HOTP counter |
| `--time N` | Unix time to use |

## Known gaps

- Secrets are not encrypted and QR codes cannot be decoded.
- The HOTP counter is not stored.

## Helping out

If it mis-reports something, attach the input; that is all I need.

## Sample output

```
921300  10s left  Example:demo
81921300  10s left  Example:demo
```

## Tests

The sample input is the fixture, with an expected report under tests/; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Output is ordered and reproducible.

## Questions

**Why one file?**
So it can be vendored into a repo and reviewed in a few minutes.

**Why not use a bigger library?**
Use one if you already depend on it. This is for scripts and CI jobs where a single file is easier to audit.

**Does it work in pipelines?**
That is the main use. Check the exit code, or parse the output.

## History

- v0.1.0: initial release.

## Scope

sugip only handles this one job. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
