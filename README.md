# Windrose on Pelican

An unofficial adapter for the publisher's native Linux Windrose dedicated server. No game executable is patched. The local build pulls the pinned publisher image directly. This repository does not mirror the game files or distribute a prebuilt image containing them.

## Deployment

For a fresh default world, the [stock Ubuntu egg candidate](egg-windrose-linux-stock.yaml)
uses Pelican's existing Yolk and Direct IP. See the
[submission comparison](PELICAN-SUBMISSION.md#stock-ubuntu-alternative)
for the cold-install results, publisher shutdown behavior and pending
client and recovery checks.

The registry workflow builds and tests an adapter-only runtime. Import [the registry egg](egg-windrose-linux-registry.yaml), create a server and start it from Pelican. During installation, the egg fetches and verifies the publisher's original Linux game layer directly from Docker Hub. The GHCR image contains the adapter and runtime dependencies. The game files live in the server volume.

Both the installer and runtime references are pinned to the [verified public GHCR build](https://github.com/TheIlluminate92/windrose-pelican/actions/runs/45924264396).

## Local build and import

Requires Docker with BuildKit on Linux amd64. Run `./build.sh`, then import `egg-windrose-linux.yaml` in Pelican. The egg uses a cache-only image, so build it on each Wings node that will host this egg. The installer creates the initial server config and save directory. Start via Pelican after installation.

Set a join password of up to 31 characters and use the primary allocation for Direct IP. Set both **World Name** and **World Difficulty** before the first start, or leave both blank for Windrose's defaults. First-world setup requires **Recover From Latest Backup** enabled. Leave the temporary high port range (49152–65535) out of the server's published allocations. Changes to these fields on existing worlds have no effect.

## What the adapter changes

- Makes the game config and save paths use the Wings-managed volume and gives the backup staging path a private writable directory.
- Waits for the real gameplay map log line. The lobby can open its listener earlier.
- When first-world settings are requested, runs the game on an unpublished high port with a temporary password. It waits for a CRC-verified native backup before sending the regular stop signal. It preserves the original archive and RocksDB directory, patches only the archived world descriptor, then verifies the same world and new settings after cold restore.
- Interrupted or unexpected first-run steps leave a held state with the original files. Do not clear `.windrose-first-run` or move its files until you have reconciled the current world and backup offline.

## Verification and known limits

The linked GitHub Actions run verified the publisher installer and first-run settings through two actual engine starts in isolation. A fresh server installed and started through Pelican from the preceding public build. The current digest adds password-length validation and passed the same isolated installer and first-run tests. The Panel reported it running, and its world files confirmed the configured name and Hard difficulty after the first-run restore. The operator then confirmed a player join after the password was shortened to fit the game's limit.

The publisher build `0.10.0.9.32-22d39a16` can segfault after reaching its shutdown path. The unmodified publisher image reproduced this in an isolated test. Its shell wrapper can mask the crash by returning 0. This adapter preserves the game's exit status. A stop is not a backup, and exit 139 does not establish that recent saves flushed.

Official references: [publisher's server guide](https://playwindrose.com/dedicated-server-guide), [publisher's Docker image](https://hub.docker.com/r/windroseserver/windroseserver), [Pelican egg docs](https://pelican.dev/docs/eggs/creating-a-custom-egg/).

## Optional player counting for Panel admins

The egg works without a telemetry plugin. This Linux build writes player
lifecycle events to `R5/Saved/Logs/R5.log`. An optional Panel integration can
read it through Wings and match successful logins to disconnects using the
same controller identifier. Keep the identifiers in memory and expose only
the total. Display unknown when the current boot's complete, recent history
is unavailable or ambiguous. Treat the result as display telemetry and
exclude it from empty-server automation.

Single-player join and leave were observed on stock Linux. Concurrent joins,
reconnects and rotation have synthetic coverage in our private Game Services
candidate and still need live validation. The public egg requires neither
that plugin nor changes to the runtime image.

See [Pelican submission notes](PELICAN-SUBMISSION.md) for the upstream path.

## Attribution

The egg builds on the [Pelican Windrose egg](https://github.com/pelican-eggs/games-steamcmd/pull/271) by nezorflame and contributors. The upstream MIT notice is included. Windrose and its game files remain the publisher's property.

OpenAI Codex assisted with implementation, tests, and documentation under the operator's direction. The game behavior statements above distinguish isolated observations from production acceptance.
