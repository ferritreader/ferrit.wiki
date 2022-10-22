### Important note

Some content in this FAQ is adapted from the [libreddit README](https://github.com/spikecodes/libreddit/blob/57d304161b3af6bee4ff849f39d80e7a6d020510/README.md) as it had existed on June 24, 2022.

## Obtaining Ferrit

### Docker images

The latest release is available as a Docker image for AMD64 hosts. To download this image, simply run:

```shell
$ docker pull ferritreader/ferrit:latest
```

ARM and ARMv7 images are planned for releases v0.1.1 and beyond.

### Binaries

Binaries for various platforms can be found on [the page for each release](https://github.com/ferritreader/ferrit/releases).

## Building Ferrit 

You can build Ferrit in two ways:

1. on your host system, which requires [Rust](https://rust-lang.org) to be installed
2. as a Docker image running [Alpine Linux](https://alpinelinux.org/), for x86-64, ARM, or ARMv7 hosts

### Cargo

Before building Ferrit from source, you are well-advised to run

```shell
$ cargo clean
```

even if you have never performed a built before.

If you intend to build Ferrit from source for the purpose of producing a release-grade binary, then you should build a release target. To do so, build:

```shell
$ cargo build --release
```

If all is successful, your target binary is at `target/release/ferrit`, relative to the repository root. This binary is yours to place in a directory in PATH. You can also use the files in `contrib/` to set up Ferrit as a systemd service; see [systemd](#systemd) below.

If you are developing Ferrit, you should _disable_ release optimizations. Your command to run is

```shell
$ cargo build
```

and the binary is at `target/debug/release`, relative to the repository root.

### Docker

To build the docker image, issue the following command at the repo root:

```shell
$ docker build -t ${IMAGE_NAME}:${TAG} -f ${DOCKERFILE} .
```

where:

* `${IMAGE_NAME}` is the desired name of the image; we recommend `ferrit`
* `${TAG}` is the image tag name; if you don't know what to use, use `latest`
* `${DOCKERFILE}` is one of: `Dockerfile` (x86-64 hosts), `Dockerfile.arm` (ARM hosts), or `Dockerfile.armv7` (ARMv7 hosts)

## Running Ferrit

By default Ferrit will listen on all addresses on port 8080 (`0.0.0.0:8080`). Use the `-a`/`--address` command-line option to bind Ferrit to a different address and `-p`/`--port` to a different port.

### Compiled binary

Simply execute the binary.

### Docker image

```shell
$ docker run --detach --publish=${PORT}:8080 ${IMAGE_NAME}:${TAG}
```

where `${PORT}` is the desired port on which you want Ferrit to listen for HTTP connections, and `${IMAGE_NAME}` and `${TAG}` are [as you defined them before](#Docker). Use `--env=${ENV_VAR_NAME}=${ENV_VAR_VALUE}` to override a user setting with the appropriate [environment variable](#settings-overrides-in-the-environment).

### Docker compose

Adapt the `docker-compose.yml` below to your needs. This file defines a basic service running, with a periodic health-check to make sure Ferrit is still active.

```yaml
version: "3.8"

services:
  web:
    image: ferritreader/ferrit:latest
    restart: always
    container_name: ferrit
    ports:
      - 8080:8080
    environment:
      - FERRIT_DEFAULT_THEME=gold
    healthcheck:
      test: ["CMD", "wget", "--spider", "-q", "--tries=1", "http://localhost:8080/settings"]
      interval: 5m
      timeout: 3s
```

### Proxying using nginx

**Important.** If you're [proxying Ferrit through an nginx reverse proxy](https://github.com/spikecodes/libreddit/issues/122#issuecomment-782226853), add
```nginx
proxy_http_version 1.1;
```
to your nginx configuration file above your `proxy_pass` line.

### systemd

You can use the systemd service available in `contrib/ferrit.service`. To install, copy the file `/etc/systemd/system/ferrit.service` and then execute 

```
# systemctl daemon-reload
```

as root to load the new .service file.

That service can be optionally configured in terms of environment variables by creating a file in `/etc/ferrit.conf`. Use the `contrib/ferrit.conf` as a template. You can also add the `FERRIT_DEFAULT_{X}` settings explained [below](#settings-overrides-in-the-environment).

If you [proxy Ferrit through nginx](#proxying-using-nginx) and both Ferrit and nginx run on the same host, you should guarantee nginx waits for this service to start. Create a file `/etc/systemd/system/ferrit.service.d/reverse-proxy.conf` with the following:

```conf
[Unit]
Before=nginx.service
```

And then `systemctl daemon-reload` as before.

## Configuring Ferrit

Ferrit server settings are controlled by command-line arguments, as specified in the helpdoc (run `ferrit --help` to view):

```
Ferrit 0.1.0
Private front-end for Reddit written in Rust

USAGE:
    ferrit [OPTIONS]

OPTIONS:
    -a, --address <ADDRESS>     Sets address to listen on [default: 0.0.0.0]
    -h, --help                  Print help information
    -H, --hsts <EXPIRE_TIME>    HSTS header to tell browsers that this site should only be accessed
                                over HTTPS [default: 604800]
    -p, --port <PORT>           Port to listen on [default: 8080]
    -r, --redirect-https        Redirect all HTTP requests to HTTPS (no longer functional)
    -V, --version               Print version information
```

## Settings overrides in the environment

Environment variables that control a user's default settings begin with `FERRIT_DEFAULT_`. A complete list along with legal and default values is given below.

| Name | Legal values | Default value |
|-|-|-|
| `FERRIT_DEFAULT_THEME` | `["system", "light", "dark", "black", "dracula", "nord", "laserwave", "violet", "gold", "rosebox", "doomone"]` | `system`      |
| `FERRIT_DEFAULT_FRONT_PAGE` | `["default", "popular", "all"]` | `default` |
| `FERRIT_DEFAULT_LAYOUT` | `["card", "clean", "compact"]` | `card` |
| `FERRIT_DEFAULT_WIDE` | `["on", "off"]` | `off` |
| `FERRIT_DEFAULT_POST_SORT` | `["hot", "new", "top", "rising", "controversial"]` | `hot` |
| `FERRIT_DEFAULT_COMMENT_SORT` | `["confidence", "top", "new", "controversial", "old"]`  | `confidence`  |
| `FERRIT_DEFAULT_SHOW_NSFW` | `["on", "off"]` | `off` |
| `FERRIT_DEFAULT_BLUR_NSFW` | `["on", "off"]` | `off` |
| `FERRIT_DEFAULT_USE_HLS` | `["on", "off"]` | `off` |
| `FERRIT_DEFAULT_HIDE_HLS_NOTIFICATION` | `["on", "off"]` | `off` |
| `FERRIT_DEFAULT_AUTOPLAY_VIDEOS` | `["on", "off"]` | `off` |

For example, to set the default user theme to "dark" and enable wide view:
```shell
$ FERRIT_DEFAULT_WIDE=on FERRIT_DEFAULT_THEME=dark ferrit
```

## Instance configuration

These environment variables control Ferrit settings that cannot be changed by a user. A variable whose default value is _(undefined)_ means that the setting is not activated unless the environment variable is defined.

| Name | Versions | Legal values | Default value |
|-|-|-|-|
| `FERRIT_SFW_ONLY` | since v0.1.1, or commit [`8906b66`](https://github.com/ferritreader/ferrit/commit/8906b66cb316d4f42a96a16871087eabeed1fffb) | any | _(undefined)_ |