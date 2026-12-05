# Test the NHS CLI on a ChatGPT dot

This tests a plain npm install on the dot's cloud computer. It does not register a plugin, install a skill, use an MCP server, or sign in to NHS services. [OpenAI's dots computer guide](https://learn.chatgpt.com/docs/dots/computers-and-apps) describes the supported cloud and connected-computer options. Use the [copy-and-paste prompt in the README](../README.md#test-the-cli-with-a-chatgpt-dot); a desktop Codex link is not a Dot installer.

## Run the cloud smoke test

Use Node 22 or 24 and npm. From a writable directory on the dot computer, run:

```sh
set -eu
node --version
npm --version
root="$PWD/.nhs-cli-demo"
umask 077
mkdir -p "$root"
npm --cache "$root/npm-cache" install --global --prefix "$root/prefix" \
  --ignore-scripts --no-audit --no-fund @steve228uk/nhs-cli@0.1.0

fixture="$(mktemp -d)"
trap 'rm -rf "$fixture"' EXIT
bin="$root/prefix/bin/nhs"
env -i PATH="$PATH" HOME="$fixture" NHS_CLI_STORAGE=encrypted-file \
  NHS_CLI_DATA_DIR="$fixture/state" \
  NHS_CLI_STATE_KEY="$(openssl rand -base64 32)" \
  sh -eu -c '"$1" --version; "$1" doctor --json; "$1" auth status --json' sh "$bin"
"$root/prefix/bin/nhs-prescriptions" --version
```

Both executables should report `0.1.0`. The doctor should report `ok: true`; auth status should show no stored session or credentials and `sessionValidity: "not-checked"`. The key is a one-time test value; the test never opens a real vault. The install stays under the dedicated prefix; it does not change the dot's system PATH. Use the same workspace and explicit executable path on later test runs. No part of this checks live connectivity to NHS.

## Keep any real sign-in on your own computer

For a real account, use the official NHS App if you don't need the experimental CLI. If you choose to test the unofficial CLI, use the [local installation guide](../INSTALL.md) on your Mac and run ordinary `nhs auth login` yourself in your own, unshared terminal. Enter the password and MFA code there, not in chat, an agent-controlled terminal, or a shared log. Start without `--save-credentials`; the CLI can keep its session in encrypted local storage backed by macOS Keychain. If you connect that Mac to your dot later, the Mac must be online and accessible to the dot. Connecting the Mac does not transfer the login to the cloud.

For an initial check after a private sign-in, use only `nhs auth status --json`; it reports local storage, not proof of a valid session. Do not copy a vault, key, or session to the cloud to make this smoke test work.
