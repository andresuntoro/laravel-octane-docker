# Laravel Octane Docker Base Images

[![Build & push Docker images](https://github.com/andresuntoro/laravel-octane-docker/actions/workflows/build.yml/badge.svg)](https://github.com/andresuntoro/laravel-octane-docker/actions/workflows/build.yml)

PHP CLI base images with Swoole, Redis, and Composer preinstalled, ready for [Laravel Octane](https://laravel.com/docs/octane).

## Images

| Docker Hub | Base OS |
|---|---|
| [`andresuntoro/octane-base`](https://hub.docker.com/r/andresuntoro/octane-base/tags) | Alpine (smallest) |
| [`andresuntoro/octane-bookworm-base`](https://hub.docker.com/r/andresuntoro/octane-bookworm-base/tags) | Debian 12 Bookworm |
| [`andresuntoro/octane-trixie-base`](https://hub.docker.com/r/andresuntoro/octane-trixie-base/tags) | Debian 13 Trixie |

## Tags

| Tag | Alpine | Bookworm | Trixie | Architectures |
|---|:---:|:---:|:---:|---|
| `8.4-swoole` | ✅ | ✅ | ✅ | amd64, arm64 |
| `8.3-swoole` | ✅ | ✅ | ✅ | amd64, arm64 |
| `8.2-swoole` | ✅ | ✅ | ✅ | amd64, arm64 |

Tags are updated in place when a new PHP patch release is picked up. To stay on an exact build, pin the image by digest.

## Usage

```bash
docker pull andresuntoro/octane-base:8.3-swoole
```

Example `Dockerfile` for a Laravel app that already has `laravel/octane` installed:

```dockerfile
FROM andresuntoro/octane-base:8.3-swoole

WORKDIR /var/www

COPY . .
RUN composer install --no-dev --optimize-autoloader

EXPOSE 8000
CMD ["php", "artisan", "octane:start", "--server=swoole", "--host=0.0.0.0", "--port=8000"]
```

Add a `.dockerignore` that excludes at least `.env`, `.git`, `vendor`, and `node_modules`.

## What's included

- **Added PHP extensions:** bcmath, exif, gd, gmp, intl, opcache, pcntl, pdo_mysql, zip
- **PECL extensions:** swoole 6.1.6, redis 6.3.0
- **Tools:** Composer 2

GD image format support depends on the variant:

| Variant | PNG, GIF | JPEG, WebP, AVIF, FreeType |
|---|:---:|:---:|
| Alpine | ✅ | – |
| Bookworm, Trixie | ✅ | ✅ |

Use a Debian variant if your app processes JPEG, WebP, or AVIF images, or draws text with TrueType fonts.

## Build locally

```bash
docker build -t octane-base:8.3-swoole -f 8.3/Dockerfile.swoole 8.3
```

## Automated builds

[GitHub Actions](.github/workflows/build.yml) builds only the Dockerfiles changed in a push to `master`. Each image is built natively for amd64 and arm64, then checked for its PHP version, extensions, and Composer. The tag is published only when both architectures pass.

| File | Published as |
|---|---|
| `<version>/Dockerfile.swoole` | `octane-base:<version>-swoole` |
| `<version>/Dockerfile.<distro>.swoole` | `octane-<distro>-base:<version>-swoole` |

To rebuild without changing a file, run the workflow manually from the Actions tab with a version such as `8.3`, or `all`.
