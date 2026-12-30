# slskdN on StartOS

[User instructions](instructions.md) · [Build and verify](#build-and-verify) · [Update procedure](UPDATING.md) · [Backup definition](startos/backups.ts) · [Checks](#security-scanning)

Open the Web UI, configure your Soulseek login and check the paths for downloads and shared music. Review incoming TCP and optional UDP requirements before changing any port forwarding.

## Package and storage

This wrapper packages [slskdN](https://github.com/snapetech-org/slskdN) for
StartOS using the public multi-architecture Docker image
`docker.io/snapetech/slskdn:2026092517-slskdn.325`.

It persists `/app`, `/downloads`, and `/music`, exposes the web UI on port
5030, and documents TCP/UDP port 50300 for Soulseek, DHT, and mesh traffic.

## Build and verify

The Start9 SDK and Docker are required:

```sh
npm ci
npm run check
npm run build
make
start-sdk verify s9pk slskdn.s9pk
```

The resulting package must be tested by sideloading it on StartOS before a
marketplace submission. Start9's current submission path is the wrapper-repo
link plus package details sent to `submissions@start9labs.com`.

Upstream: <https://github.com/snapetech-org/slskdN>

The wrapper uses StartOS SDK 4.0.0 and its dependency builder API. Regenerate the lockfile from a clean dependency tree when upgrading the SDK to avoid retaining obsolete bundled tooling.

## Security scanning

Run scripts/security-scan-local.sh for local Semgrep Community Edition and applicable Trivy scans. GitHub Actions Semgrep and Trivy scans run only on private ephemeral JIT runners. CodeQL is allowed. See [the scanning guide](docs/security-scanning.md) for offline setup and updates. Run scripts/install-security-hooks.sh once to enable the staged Semgrep pre-commit hook.
