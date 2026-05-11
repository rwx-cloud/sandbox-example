# sandbox-example

A Node.js example app for demonstrating [RWX sandboxes](https://www.rwx.com/docs/sandboxes).

## What's in here

- `src/` and `test/` — a small Node.js app with Jest tests
- `.rwx/sandbox.yml` — the sandbox configuration. Run `rwx sandbox exec -- <command>` to execute commands in the cloud sandbox
- `.rwx/ci.yml` — the full CI pipeline. Run `rwx run .rwx/ci.yml --wait` to run it locally

## Try it

Clone the repo:

```bash
git clone https://github.com/rwx-cloud/sandbox-example.git
cd sandbox-example
```

Run tests in a cloud sandbox:

```bash
rwx sandbox exec -- npm test
```

Run the full CI pipeline:

```bash
rwx run .rwx/ci.yml --wait
```
