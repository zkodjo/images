# images

The upstream images of a [Pangolin](https://github.com/fosrl/pangolin) stack, rebuilt every day with current OS packages. Use these in place of the upstream image when upstream is slow to fix OS package CVEs.

| Folder | Upstream | OS | Image |
|---|---|---|---|
| `pangolin/` | `fosrl/pangolin` | Debian | `ghcr.io/zkodjo/pangolin` |
| `gerbil/` | `fosrl/gerbil` | Alpine | `ghcr.io/zkodjo/gerbil` |
| `traefik/` | `traefik` | Alpine | `ghcr.io/zkodjo/traefik` |
| `geoipupdate/` | `ghcr.io/maxmind/geoipupdate` | Alpine | `ghcr.io/zkodjo/geoipupdate` |

All images are built for `linux/amd64` only.

## How it works

`.github/workflows/build.yaml` runs on push to main, on pull requests, daily at 10:23 UTC, and by hand. Daily and manual runs build all images. Pushes and pull requests start the workflow only if a file in an image folder changed, and build only the images whose folder changed. The other jobs start, then skip their steps. A change to `build.yaml` alone builds nothing: run the workflow by hand to test it. For each image it:

1. Reads the upstream tag from the `FROM` line.
2. Builds with `--pull`, so it starts from the newest upstream image for that tag. The Dockerfile runs `apk upgrade` (Alpine) or `apt-get upgrade` (Debian).
3. Fails if the image user is different from upstream.
4. Scans the image with Trivy. This step only reports. It does not stop the push.
5. On main only: pushes two tags.
   - `<upstream tag>`, for example `v3.8.3`. This tag moves with each rebuild.
   - `<upstream tag>-<date>`, for example `v3.8.3-20261220`. Use it to roll back.

`.github/workflows/renovate.yaml` runs Renovate daily, on push to main, and by hand. It opens a pull request when upstream releases a new tag. Minor and patch updates merge without help after the checks pass. Major updates wait for you.

`.github/workflows/trivy.yaml` scans the repo files for secrets and vulnerable dependencies.

## Setup

The build needs no secrets. It pushes with the built-in `GITHUB_TOKEN`.

Renovate needs a token. Without it, Renovate is skipped with a warning.

1. Make a fine-grained personal access token for this repository only, with read and write access to: Contents, Pull requests, Issues, Commit statuses, Workflows.
2. Add it to this repo as the Actions secret `RENOVATE_TOKEN` (Settings, Secrets and variables, Actions).
3. Run the renovate workflow by hand.

GitHub stops scheduled workflows in a public repo after 60 days with no activity. The merged Renovate updates count as activity. If the daily build stops, start it again on the Actions tab.

## Use the images

```yaml
image: ghcr.io/zkodjo/pangolin:1.28.3
```

The daily rebuild changes the image behind the same tag, so the server must pull again to get it: `docker compose pull && docker compose up -d`, or a tool that does this.

## Add an image

1. Find the OS and the user of the upstream image: `trivy image --format json <image>`, then read `Metadata.OS` and `Metadata.ImageConfig.config.User`.
2. Make a folder with a Dockerfile. Copy `gerbil/Dockerfile` for Alpine or `pangolin/Dockerfile` for Debian and Ubuntu. The second one switches off third-party apt repos during the upgrade, so the app version does not change.
3. If upstream runs as a non-root user, add `USER root` before `RUN` and the upstream user after it. The user check fails the build if you forget.
4. Add the folder name to `matrix.image` in `build.yaml`.

This does not work for distroless or scratch images (no package manager). It does not fix CVEs in the application itself. Those need a new upstream release.
