# hush

Masks secrets in command output before they land in a terminal, a log or an agent transcript. Written in [Blood](https://github.com/anomalyco/blood).

```sh
docker compose config | hush
hush -- ps eww -p 1234
```

```
GITHUB_TOKEN=[hushed]
DATABASE_URL: postgres://app:[hushed]@db:5432/app
```

`hush` is best effort: it knows common variable names and token shapes, not every secret. Clean output is not proof that nothing leaked.

## Handoff prompt

Paste this into your coding agent:

```text
Set up hush for me.

1. Clone https://github.com/pat-eason/hush into a new directory and read README.md.
2. Get Blood 0.0.25. If `blood` is already installed, run `blood toolchain install 0.0.25`.
   If not, download https://raw.githubusercontent.com/anomalyco/blood/HEAD/tools/install/install.sh,
   read it, run `sh install.sh --version 0.0.25` and add ~/.blood/bin to PATH.
3. In the clone, run `blood test`, then `blood build hush.main -o bin/hush`. Stop and report any failure.
4. Check it with a made-up value: `echo "API_TOKEN=not-a-real-secret" | ./bin/hush`
   should print `API_TOKEN=[hushed]`.

Rules: never test with real secrets or print environment variables. hush is best effort,
so keep treating its output as possibly sensitive. Ask before putting it on PATH.
To change the code, read https://github.com/anomalyco/blood/blob/v0.0.25/skills/blood/SKILL.md first,
add a test with a synthetic value, and work on a branch.
```

## Build

You'll need Blood 0.0.25 (pre-alpha) and Clang 16+; I've only built and tried it on macOS arm64.

```sh
blood test
blood build hush.main -o bin/hush
```

## Use

Two ways to run it:

- `cmd | hush`: filters stdin line by line, so it works with `docker logs -f` (it only sees stderr if you add `2>&1`)
- `hush -- cmd args...`: runs the command, filters stdout and stderr, and returns its exit status

## What it masks

- Values of secret-sounding names (`*TOKEN*`, `*SECRET*`, `*PASSWORD*`, `*API_KEY*`, `*PRIVATE_KEY*`, `AUTHORIZATION` and similar) in `KEY=value`, `key: value` and JSON
- YAML block values (`KEY: |-`) and `name:` / `value:` pairs under those names
- `--password x` style flags
- PEM private key blocks
- Known token shapes (GitHub, GitLab, Slack, Linear, Notion, npm, AWS, Google, Stripe, SendGrid, Twilio, Sonar, `sk-`, JWTs) and `Bearer` values
- Slack webhook URLs
- Passwords in URLs, and tokens used as the URL username
- The password in `-u user:password` and `--user user:password`

## What it misses

- A secret under an ordinary name with no recognizable shape (`FOO=abc123`)
- An unquoted value with spaces in the middle of a line (only the first word gets masked)
- Short flags like `-p hunter2`
- Base64 blobs under ordinary keys (think a Kubernetes `Secret`)

The shapes were checked against secrets found in real commit history; the tests use made-up copies of them.

## Limits of `--` mode

- Output shows up when the command exits, not as it runs; use the pipe for long-running commands
- stdin is not passed to the command
- A command killed by a signal returns status 1
