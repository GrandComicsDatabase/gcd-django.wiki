## Choose a development environment

Start with [Docker Compose](https://github.com/GrandComicsDatabase/gcd-django/blob/beta/docs/development/CORE_SETUP.md#docker-default)
for the quickest local setup. The main `gcd-django` repository contains the
application, database configuration, and sample data setup. No separate
Docker repository is needed.

| Environment | Choose this when | Guide |
| --- | --- | --- |
| Docker Compose | You want the quickest local setup | [Docker quick start](https://github.com/GrandComicsDatabase/gcd-django/blob/beta/docs/development/CORE_SETUP.md#docker-default) |
| Native macOS | You want to run Python and MySQL directly on your Mac without Docker | [macOS](https://github.com/GrandComicsDatabase/gcd-django/blob/beta/docs/development/NATIVE_MACOS.md) |
| Native Ubuntu 24.04 LTS | You want a Docker-free Linux setup | [Ubuntu](https://github.com/GrandComicsDatabase/gcd-django/blob/beta/docs/development/NATIVE_UBUNTU.md) |
| Windows with WSL2 | You want to develop in Ubuntu on Windows, with or without Docker | [WSL2](https://github.com/GrandComicsDatabase/gcd-django/blob/beta/docs/development/WSL2.md) |
| VS Code Dev Container | You want VS Code to open and manage a local Docker environment | [Dev Container](https://github.com/GrandComicsDatabase/gcd-django/blob/beta/docs/development/DEV_CONTAINER.md) |

Use `beta` for a new checkout unless a maintainer directs you to another
branch. Follow the guide for the branch you are working on, and check its
platform requirements and tested configurations. If you already run GCD
locally, read the guide's isolation and backup instructions before running
setup.

Use WSL2 rather than installing directly on Windows.

## Sample data, public dumps, and search

Start with the sample catalog. It includes local test accounts, a dummy cover,
and sample revision history for testing edits and approvals. Keep the
development server local; the sample accounts are not for beta or production.

The optional [public catalog dump](https://github.com/GrandComicsDatabase/gcd-django/blob/beta/docs/development/CORE_SETUP.md#full-gcd-catalog-dump)
and [Elasticsearch setup](https://github.com/GrandComicsDatabase/gcd-django/blob/beta/docs/development/CORE_SETUP.md#optional-elasticsearch-search)
use the standard Docker Compose setup, not the native or Dev Container quick
start. Public dumps do not include uploaded cover images, and imported records
generally lack the revision history needed for editing. Use the sample records
to test editing. A full-catalog search rebuild can take several hours and
requires a dump with valid catalog relationships.

## Help

Check [supported versions](https://github.com/GrandComicsDatabase/gcd-django/blob/beta/docs/development/SUPPORTED_VERSIONS.md)
and [troubleshooting](https://github.com/GrandComicsDatabase/gcd-django/blob/beta/docs/development/TROUBLESHOOTING.md)
first. When asking for help on [gcd-tech](https://groups.google.com/g/gcd-tech),
include your setup method, operating system, branch, and the relevant error.
Remove passwords, tokens, and other private information from logs. If your
change needs real cover images or services you have not configured locally,
ask there about testing on the beta site.
