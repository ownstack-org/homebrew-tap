# Hamster CLI checksum

`hamster.sha256` lists the sha256 of each Hamster CLI build that
https://hamster.ownstack.org/install will install, one per line
(`<sha256>  hamster`). The installer downloads the CLI from
hamster.ownstack.org and installs it only if its hash is listed here, so this
file is a second source, kept outside the Hamster server.

To check by hand:

```bash
curl -fsSL https://hamster.ownstack.org/cli/hamster -o hamster
shasum -a 256 hamster   # must be one of the lines in hamster.sha256
```

A CLI change adds its new line here before it deploys, and the old line is
removed once the new CLI is live.
