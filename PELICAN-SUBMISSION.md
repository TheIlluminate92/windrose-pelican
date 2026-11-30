# Windrose native Linux contribution

The community package uses the public [adapter-only runtime](https://github.com/TheIlluminate92/windrose-pelican/pkgs/container/windrose-pelican-runtime). The importer and runtime fetch the pinned version through normal Pelican operations. During install, the adapter verifies the publisher's original Docker layer and extracts the unchanged Linux server into the Wings-managed volume. The public adapter image does not contain game files.

## Upstream order

1. [Pelican Yolks PR #386](https://github.com/pelican-eggs/yolks/pull/386) is open for maintainer review as of November 29, 2026. The reviewed head is `8c74f9ce68a53341109016370ca8a5a7fec2ece7`. It includes the bounded installer, pinned publisher and build dependencies, runtime source, and license. The startup wrapper lives in the image so a game-panel user cannot edit it through the server volume. The [Games SteamCMD contribution policy](https://github.com/pelican-eggs/games-steamcmd/blob/0547150ac32eceac7a1aefb2353aae36b5d2f321/CONTRIBUTING.md) requires an approved stock Yolk.
2. After upstream publishes the Yolk, pin its immutable digest for both the installer and runtime. Import it into Pelican and create an isolated fresh Linux amd64 server. Verify install, first-start world settings, recovery, and a real Direct IP join on that image. Export the tested egg from Panel and record its checksum with the Yolk source commit and image digest.
3. Submit the exported native Linux egg and its README as an alternate in [the existing Windrose directory](https://github.com/pelican-eggs/games-steamcmd/tree/0547150ac32eceac7a1aefb2353aae36b5d2f321/windrose), alongside the existing SteamCMD egg. Coordinate placement with the maintainers because this Linux package obtains the game from the publisher's Docker image. The native Linux egg submission is pending.

## Reviewer build and verification

Build from the root of the [Yolks review checkout](https://github.com/pelican-eggs/yolks/pull/386) on Linux amd64 with Docker BuildKit:

```sh
docker build --platform linux/amd64 -t windrose-yolk:review games/windrose
```

The [independent exact-head run](https://github.com/TheIlluminate92/windrose-pelican/actions/runs/45926403624) checked out the Yolks commit above, built its recipe, installed the pinned publisher payload, and verified the requested world settings and gameplay after cold restore. Its game container ran without network access and the workflow did not publish an image.

The [registry egg](egg-windrose-linux-registry.yaml) separately pins the community GHCR manifest `sha256:6011d494baf9d8de7e6c7213619b5e28eb16e7c6211a4545f3fee707e2366cc9` for both images. Its [password-limit build](https://github.com/TheIlluminate92/windrose-pelican/actions/runs/45924264396) passed isolated actual-engine install and first-run CI. A real Direct IP join was observed in Pelican with the preceding public image and a shorter password. Pelican-maintained image publication and live acceptance of its exported egg are still open.

## Reviewer test notes

- Platform is Linux amd64. Direct IP uses the primary game allocation, and join passwords are limited to 31 characters.
- For first-run testing, choose a world name and preset, enable recovery from latest backup, and leave the high port range unpublished. Verify gameplay readiness, the same restored world, and the requested preset. Later starts preserve that world.
- The vendor build can exit 139 after regular shutdown. Report it as a publisher crash. A native backup and a successful cold restore were independently observed.
- Player-count integration is optional and outside the egg/Yolk submission.

## Proposed egg PR description

Add a native Linux Windrose deployment path using the publisher's pinned Linux payload. The approved Yolk supplies the adapter, while Pelican installation downloads the original game files directly from the publisher. Wings owns the persistent configuration and save paths. The egg exposes Direct IP and supported settings, applies optional world settings on first launch, and preserves the existing world on later starts.

The contribution is based on the existing Windrose egg and preserves its upstream attribution and MIT notice. OpenAI Codex assisted with implementation, testing, and documentation. See the public source and verification links above.
