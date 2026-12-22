# dos2unix

Container images with [dos2unix](https://waterlander.net/dos2unix/), which converts the line breaks of text files between DOS, Unix and old Mac OS format. `unix2dos`, `mac2unix` and `unix2mac` are included. The programs are compiled from the signed release tarball on Ubuntu and Alpine, for `linux/amd64` and `linux/arm64`, and the images are rebuilt when dos2unix publishes a release and when the base image changes.

This is an unofficial build, not affiliated with or endorsed by the dos2unix project. Report problems with the image in this repository and dos2unix bugs in [its bug tracker](https://sourceforge.net/p/dos2unix/bugs/).

## Quick start

Convert files in the current directory to Unix line breaks:

```sh
docker run --rm --user "$(id -u):$(id -g)" -v "$PWD:/work" \
  ghcr.io/randomcontainers/dos2unix setup.sh notes.txt
```

```
dos2unix: converting file setup.sh to Unix format...
dos2unix: converting file notes.txt to Unix format...
```

The files are changed in place. Binary files and symbolic links are skipped, with a message on standard error. A few more commands:

```sh
# Write the result to a new file and keep the original
docker run --rm --user "$(id -u):$(id -g)" -v "$PWD:/work" \
  ghcr.io/randomcontainers/dos2unix -n windows.csv unix.csv

# Convert to DOS line breaks
docker run --rm --user "$(id -u):$(id -g)" -v "$PWD:/work" \
  --entrypoint unix2dos ghcr.io/randomcontainers/dos2unix readme.txt

# Convert standard input to standard output
docker run --rm -i ghcr.io/randomcontainers/dos2unix < windows.csv > unix.csv
```

The entrypoint runs `dos2unix` under `tini`, so its options go after the image name. `--entrypoint` selects `unix2dos`, `mac2unix` or `unix2mac` instead. The image has no default arguments: without any, dos2unix converts standard input. `--help` lists the options, and the [manual](https://waterlander.net/dos2unix/doc/man1/dos2unix.htm) describes them.

## Finding files with DOS line breaks

`-i` counts the DOS, Unix and Mac line breaks of each file and changes nothing. The other columns show the byte order mark and whether dos2unix takes the file for text or binary:

```sh
docker run --rm --user "$(id -u):$(id -g)" -v "$PWD:/work" \
  ghcr.io/randomcontainers/dos2unix -i setup.sh notes.txt
```

```
      12       0       0  no_bom    text    setup.sh
       0      40       0  no_bom    text    notes.txt
```

`-ic` prints only the names of the text files that have DOS line breaks. A file where only the byte order mark or the UTF-16 encoding would change is not listed. The exit status is 0 either way, so a check in CI has to look at the output:

```sh
files="$(git ls-files -z '*.sh' | xargs -0 docker run --rm --user "$(id -u):$(id -g)" -v "$PWD:/work" \
  ghcr.io/randomcontainers/dos2unix -ic)"
if [ -n "$files" ]; then
  echo "DOS line breaks in:" "$files"
  exit 1
fi
```

## Character sets

By default only line breaks change, with two exceptions. dos2unix removes a UTF-8 byte order mark, which `-b` keeps, and a UTF-16 file that starts with a byte order mark is written as UTF-8. Use `-u` to keep UTF-16, and `-ul` or `-ub` for UTF-16 files without a byte order mark, little-endian or big-endian.

`-iso`, `-850`, `-1252` and the other code page options also convert between a DOS or Windows code page and ISO 8859-1. They do not produce UTF-8.

## What is in the image

- `dos2unix` and `unix2dos` in `/usr/local/bin`, and the symbolic links `mac2unix` and `unix2mac`. They link only the C library.
- UTF-16 support is compiled in.

Not included: the man pages and the translations, so messages are always in English.

## Default or slim

dos2unix's default image adds no other tools, so `latest` and `slim` are the same image, with the contents listed above. Use `latest` to run it and the `slim` tags as a base for your own image.

## Tags

`<version>` is a dos2unix release such as `7.5.8`. `<minor>` and `<major>` are its shorter forms, `7.5` and `7`, and follow the newest release in that series. Each row lists the default tag and its `slim` twin, which point to the same image.

| Tags | Base |
|---|---|
| `latest`, `slim` | Ubuntu |
| `<version>`, `<version>-slim` | Ubuntu |
| `<minor>`, `<minor>-slim`, `<major>`, `<major>-slim` | Ubuntu |
| `ubuntu`, `slim-ubuntu` | Ubuntu |
| `<version>-ubuntu`, `<version>-slim-ubuntu` | Ubuntu |
| `<minor>-ubuntu`, `<minor>-slim-ubuntu`, `<major>-ubuntu`, `<major>-slim-ubuntu` | Ubuntu |
| `<version>-ubuntu26.04`, `<version>-slim-ubuntu26.04` | Ubuntu 26.04 |
| `alpine`, `slim-alpine` | Alpine |
| `<version>-alpine`, `<version>-slim-alpine` | Alpine |
| `<minor>-alpine`, `<minor>-slim-alpine`, `<major>-alpine`, `<major>-slim-alpine` | Alpine |
| `<version>-alpine3.24`, `<version>-slim-alpine3.24` | Alpine 3.24 |

The images are currently built on Ubuntu 26.04 and Alpine 3.24. Tags without a distro version move to the next distro release when the project does; tags ending in `ubuntu26.04` or `alpine3.24` stay on that release and are no longer rebuilt once the project moves to the next one. Every tag of the current dos2unix version, including the exact version, is rebuilt in place (see [Updates](#updates)), so pin a digest when you need the same bytes every time.

## Platforms

`linux/amd64` and `linux/arm64`, for both Ubuntu and Alpine. Both are compiled natively on GitHub-hosted runners, without emulation.

## Files and permissions

The working directory is `/work`. The image runs as UID 1000, and any other UID works too: `HOME` is then `/`, and caches go to `/cache`, which anyone can write to. How to get output files owned by you depends on how you run containers:

| Runtime | Flag |
|---|---|
| Docker on Linux (rootful), GitHub Actions | `--user "$(id -u):$(id -g)"` |
| Rootless Podman | `--userns=keep-id` |
| Rootless Docker | `--user 0:0` (root in the container is your user on the host) |
| Docker Desktop on macOS or Windows | none, file ownership is mapped for you |

In-place conversion writes a temporary file in the same directory, gives it the permissions, owner and group of the original and renames it over the original. The directory therefore has to be writable, and other hard links to the file keep the old content. The modification time is the time of the conversion unless you pass `-k`.

Only root can give a file to another user, and other users can only choose a group they belong to. `--user "$(id -u):$(id -g)"` passes your primary group alone, so a file that belongs to another user, or to one of your other groups, cannot keep its owner and group. Pass one of these two options rather than rely on the default: with `--no-allow-chown` dos2unix reports `Failed to change the owner and group of temporary output file`, leaves that file as it was, goes on with the next one and exits with a non-zero status, and with `--allow-chown` the converted file belongs to the user and group of the container. To keep the group, add it with `--group-add "$(stat -c %g <file>)"`. With rootful Docker, `--user 0:0` keeps any owner and group.

## Extending the slim image

Use a `slim` tag as the base for your own image. `slim`, `slim-ubuntu` and `slim-alpine` move to each new dos2unix release and are rebuilt when the base image changes. Switch to root to install more, then back:

```dockerfile
FROM ghcr.io/randomcontainers/dos2unix:slim-ubuntu@sha256:...
USER root
RUN apt-get update \
 && apt-get install -y --no-install-recommends git \
 && rm -rf /var/lib/apt/lists/*
USER 1000:1000
```

With `git` in the image, a script can list the tracked files and convert them in one container. On Alpine, start from `slim-alpine` and use `apk add --no-cache git`. The entrypoint is `["tini", "--", "dos2unix"]`; set your own `ENTRYPOINT` if your image runs something else. To pick up new dos2unix releases and base image fixes, let Dependabot or Renovate update the digest in your `FROM` line.

Everything the image adds is under `/usr/local`. `/usr/local/share/randomcontainers/dos2unix/` holds the version, the source URLs, the build options, the license files and `runtime-deps`, the list of distro packages dos2unix needs at run time. It is empty on Ubuntu, and on Alpine it names musl by its `so:` name.

## Verifying

Each image has a build provenance attestation from this repository's GitHub Actions run, signed by the shared build workflow in `randomcontainers/ci`:

```sh
gh attestation verify oci://ghcr.io/randomcontainers/dos2unix:latest \
  --repo randomcontainers/dos2unix --signer-repo randomcontainers/ci
```

Each image also has a keyless cosign signature from the same workflow, for admission controllers that check cosign signatures:

```sh
cosign verify ghcr.io/randomcontainers/dos2unix:latest \
  --certificate-identity https://github.com/randomcontainers/ci/.github/workflows/build.yml@refs/tags/v1 \
  --certificate-oidc-issuer https://token.actions.githubusercontent.com \
  --certificate-github-workflow-repository randomcontainers/dos2unix
```

Each platform image also carries an SPDX SBOM that lists every distro package with its version:

```sh
docker buildx imagetools inspect ghcr.io/randomcontainers/dos2unix:latest --format '{{ json .SBOM }}'
```

Before compiling, the build checks the tarball against the SHA-256 recorded in `package.yml` and its signature against the key of dos2unix's maintainer, Erwin Waterlander, in `keys/dos2unix-release.gpg` (fingerprint `B05C 1F8E AF96 9131 EEF7 193E C0EC E121 2D2B 0526`). Releases have been signed with this key since 7.5.8. The [announcement of the new key](https://waterlander.net/key-transition-2026.txt.asc) is signed with it and with the key used before, `F8F1 BEA4 9049 6A09 CCA3 28CC 38C1 F572 B127 25BE`. Both signatures were checked before the key was added here, the older one against the copy of the old key in Debian's dos2unix package.

## Updates

The project checks the [release tarballs](https://waterlander.net/dos2unix/files/) on waterlander.net several times a day and skips betas. A release is picked up once its tarball is 24 hours old and its signature is there. The new version and the tarball's SHA-256 are then committed to `package.yml` and the images are rebuilt. A release signed with a key that is not in `keys/dos2unix-release.gpg` fails to build until the key is added. Only the newest release is built; tags of older versions stay as they were last built.

The images of the current version are also rebuilt when the Ubuntu or Alpine base image changes and at least every 7 days, so distro security fixes reach the current tags.

## Building

```sh
docker build -f Dockerfile.ubuntu --target slim \
  --build-arg VERSION=<version> \
  --build-arg SOURCE_SHA256=<sha256 from package.yml> \
  -t dos2unix:local .
```

Use `Dockerfile.alpine` for the Alpine image. `--build-arg JOBS=<n>` limits the number of parallel compile jobs.

## Licenses

dos2unix is licensed under the FreeBSD variant of the BSD license, which SPDX calls `BSD-2-Clause`, and that is the image's license label. Its copyright holders are Erwin Waterlander, Christian Wurll, Bernd Johannes Wuebben and Benjamin Lin. `querycp.c` and its header are in the public domain.

`/usr/local/share/randomcontainers/dos2unix/licenses/` has dos2unix's `COPYING.txt` and `NOTICES`, which collects the license comment of each source file. The Ubuntu and Alpine packages in the image keep their own licenses. The SBOM lists them.

`/usr/local/share/randomcontainers/dos2unix/source` lists the URLs of the tarball and signature each image was built from. The build applies no patches.

The files in this repository are available under the MIT license, see [LICENSE](LICENSE).

## Requesting a tool

To suggest another tool, use the [Request a tool](https://github.com/randomcontainers/.github/issues/new?template=tool-request.yml) form.
