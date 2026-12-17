# Pre-configured CKAN Docker images

This is the repository of the official [Docker images](https://hub.docker.com/r/ckan/ckan-base/) for [CKAN](https://github.com/ckan/ckan/).

Please raise issues or code contributions at [github:ckan/ckan-docker-base](https://github.com/ckan/ckan-docker-base)

The images will usually be used as a Docker Compose install in conjunction with other Docker images that make up the CKAN platform. The official CKAN Docker install is located here: [ckan-docker](https://github.com/ckan/ckan-docker)

The following CKAN versions are available in base or dev forms. They are distinguished from one another using different Docker image tags:

| CKAN Version | Type |  Base image | Docker tag | Notes |
| --- | --- | --- | --- | --- |
| **2.12.x** | **base image** | `python:3.14-slim-bookworm` | `ckan/ckan-base:2.12`, `ckan/ckan-base:2.12.1`, `ckan/ckan-base:2.12-py3.14`, `ckan/ckan-base:2.12.1-py3.14`          |  |
| **2.12.x** | **dev image**  | `python:3.14-slim-bookworm` | `ckan/ckan-dev:2.12`, `ckan/ckan-dev:2.12.1`, `ckan/ckan-dev:2.12-py3.14`, `ckan/ckan-dev:2.12.1-py3.14`            |  |
| 2.11.x | base image | `python:3.10-slim-bookworm` | `ckan/ckan-base:2.11`, `ckan/ckan-base:2.11.7`, `ckan/ckan-base:2.11-py3.10`, `ckan/ckan-base:2.11.7-py3.10`          |  |
| 2.11.x | dev image  | `python:3.10-slim-bookworm` | `ckan/ckan-dev:2.11`, `ckan/ckan-dev:2.11.7`, `ckan/ckan-dev:2.11-py3.10`, `ckan/ckan-dev:2.11.7-py3.10`            |  |

The following legacy versions are **no longer supported**:

| CKAN Version | Type |  Base image | Docker tag | Notes |
| --- | --- | --- | --- | --- |
| 2.10.x | base image | `python:3.10-slim-bookworm` | `ckan/ckan-base:2.10-py3.10`, `ckan/ckan-base:2.10.11-py3.10` |  |
| 2.10.x | dev image  | `python:3.10-slim-bookworm` | `ckan/ckan-dev:2.10-py3.10`, `ckan/ckan-dev:2.10.11-py3.10`   |  |
| 2.10.x | base image | `alpine:3.17`               | `ckan/ckan-base:2.10.10`, `ckan/ckan-base:2.10`               | :warning: Deprecated. Please use a Python/Debian based image |
| 2.10.x | dev image  | `alpine:3.17`               | `ckan/ckan-dev:2.10.10`, `ckan/ckan-dev:2.10`                 | :warning: Deprecated. Please use a Python/Debian based image |
| 2.9.x  | base image | `python:3.9-slim-bookworm`  | `ckan/ckan-base:2.9-py3.9`, `ckan/ckan-base:2.9.11-py3.9`    |  |
| 2.9.x  | dev image  | `python:3.9-slim-bookworm`  | `ckan/ckan-dev:2.9-py3.9`, `ckan/ckan-dev:2.9.11-py3.9`      |  |
| 2.9.x  | base image | `alpine:3.15`               | `ckan/ckan-base:2.9.11`, `ckan/ckan-base:2.9`                | :warning: Deprecated. Please use a Python/Debian based image |
| 2.9.x  | dev image  | `alpine:3.15`               | `ckan/ckan-dev:2.9.11`, `ckan/ckan-dev:2.9`                  | :warning: Deprecated. Please use a Python/Debian based image |
| master | base image | `python:3.14-slim-bookworm` | `ckan/ckan-base:master`, `ckan/ckan-base:master-py3.14`      | Built daily, do not use in production |
| master | dev image  | `python:3.14-slim-bookworm` | `ckan/ckan-dev:master`, `ckan/ckan-dev:master-py3.14`        | Built daily, do not use in production |

In addition to the Docker tags listed above, there are additional ones published for each of these images [releases](https://github.com/ckan/ckan-docker-base/releases), in the form:

  ckan/ckan-base:{major_version}-py{python_version}-{release_name}


Older CKAN versions might be available as [image tags](https://hub.docker.com/r/ckan/ckan-base/tags) but note that these are not supported as per [CKAN's release policy](https://docs.ckan.org/en/latest/maintaining/releases.html#supported-versions).


### Repo structure

Each CKAN version is located in separate repo containing:

```
ckan-X.XX
├── Dockerfile          # Dockerfile for the image (in older versions there might be one for alpine and one for python)
├── VERSION.txt         # Full CKAN version built (eg. 2.11.7, 2.10.10)
├── PYTHON_VERSION.txt  # Python version used (eg. 3.10)
└── setup               # Setup scripts used by the images
    ├── prerun.py
    ├── start_ckan_development.sh
    ├── start_ckan.sh
    ├── unsafe.cert
    └── unsafe.key

```

`start_ckan.sh` contains environment variables to configure the behavior of the [uWSGI](https://uwsgi-docs.readthedocs.io/en/latest/) server that runs CKAN.
See [here](https://github.com/ckan/ckan-docker#uwsgi-command-line-arguments) to find the documentation of the available options.

### What happens when a container starts

`start_ckan.sh` (and `start_ckan_development.sh` in the dev images) runs these steps, in this order:

1. Generates `SECRET_KEY`, `WTF_CSRF_SECRET_KEY` and the API token secrets into `ckan.ini`, if `SECRET_KEY` is empty there. The development script also writes `CKAN__PLUGINS` into `ckan.ini` at this point.
2. Runs `prerun.py`, which does the following unless `MAINTENANCE_MODE=true`:
    1. waits for the main database (`CKAN_SQLALCHEMY_URL`)
    2. writes `CKAN__PLUGINS` into `ckan.plugins` in `ckan.ini`
    3. runs `ckan db init`
    4. waits for the DataStore database and sets its permissions (`CKAN_DATASTORE_WRITE_URL`)
    5. checks Solr
    6. creates the sysadmin from `CKAN_SYSADMIN_NAME`, `CKAN_SYSADMIN_PASSWORD` and `CKAN_SYSADMIN_EMAIL`, if that user does not exist yet
3. Runs every `*.sh` and `*.py` file in `/docker-entrypoint.d/`, in name order. Images built on these ones add their own start-up steps there.
4. Starts CKAN.

#### Database migrations at start-up

From CKAN 2.11, `ckan db init` is an alias of `ckan db upgrade`, which applies CKAN's own migrations and then the pending migrations of **every enabled plugin**. So every start brings the database up to date for all the plugins in `CKAN__PLUGINS`, and a script in `/docker-entrypoint.d/` does not need to run `ckan db upgrade -p <plugin>` for them. (CKAN 2.9 and 2.10 only apply CKAN's own migrations here; plugins still need `-p`.)

Things to know:

- **Only enabled plugins are migrated.** Adding a plugin to `CKAN__PLUGINS` applies its migrations on the next start. Removing it does not reverse them.
- **CKAN chooses the order plugins are migrated in**: alphabetical by plugin name in CKAN 2.11 and 2.12, not the order of `CKAN__PLUGINS`. Each plugin's migrations are tracked separately, so one plugin cannot declare that its migrations need another plugin's. A plugin's migrations can rely on CKAN's own tables, which are always migrated first, but not on another plugin's tables: on an empty database, a plugin whose migrations need tables from a plugin that sorts after it fails on every start.
- **The plugin list is written before `ckan db init` runs**, so the migrations follow `CKAN__PLUGINS` even when an image's `ckan.ini` lists different plugins.
- **Migrations run on every start, before CKAN serves requests.** A long migration, such as an index build on a large table, delays every start while it runs; use `CREATE INDEX CONCURRENTLY` and allow for it in any start-up health check.
- To manage migrations yourself, for example to run plugins in a particular order, set `MAINTENANCE_MODE=true`, which skips all of `prerun.py`'s steps, and run the ones you need in your own start-up script: `ckan db upgrade --skip-plugins` for CKAN's own migrations, then `ckan db upgrade -p <plugin>` for each plugin in the order you need.

### Release

Images are built and pushed to the Docker Hub after a new [release](https://github.com/ckan/ckan-docker-base/releases)
is published.
All non-trivial changes to this repo (certainly those which affect the images) should be
done via a Pull Request. This will trigger automated tests that check that the image
builds fine and perform some basic tests, but more thorough local testing might be necessary.

Once the maintainers decide it's time to do a new release, changes should be documented as
part of the release notes. Publishing the new release will trigger the actions that push
the images to Docker Hub.

#### Doing a new CKAN release

1. Create a new branch `patch-releases-MM-YYYY`.
2. Change the `VERSION.txt` file on each version folder to be the relevant release branch instead of a tag (e.g. `dev-v2.11` instead of `2.11.3`)
3. Push the changes to trigger the build actions and create a PR. Make sure there are no build errors. Re-run if the release
   branches had significant changes.
4. Once the CKAN release is tagged, change back the `VERSION.txt` to the newly released tag (e.g. `2.11.7`)
5. Merge the `patch-releases-MM-YYYY` branch, create a `vYYYYMMDD` tag in this repo and create a new release
   to trigger the publishing to Docker Hub.

### Building the images locally

The images can be built locally for development and debugging purposes

> [!WARNING]
> Do not push images directly to the Docker Hub locally. Use the proper release process described
> above.

All operations are done using the `build.sh` script located at the root of the repository.

```
Usage: ./build.sh <action> [<params>]
Available actions:
  versions                                - Shows the current CKAN versions used
  build <version> [base|dev] [py version] - Builds images for a CKAN version
                                          - Pass 'base' or 'dev' to just build these.
                                          - Optionally specify a Python version.
  push  <version>                         - Pushes images to the Docker Hub

```
In the absence of a specified Python version, the version defined in PYTHON_VERSION.txt
will be used as the default

For instance:

```
./build.sh build 2.11
./build.sh build master
./build.sh build 2.11
./build.sh build 2.10 base
./build.sh build 2.9 dev
./build.sh build 2.11 3.11
./build.sh build 2.9 3.10
./build.sh build 2.11 base 3.11
./build.sh build 2.10 dev 3.10
```

### Building the images directly

Of course the images can be built directly

For instance:

```
docker build --build-arg=ENV=base --build-arg=CKAN_REF=ckan-2.11.3 --build-arg=PYTHON_VERSION=3.11 -t ckan/ckan-base:2.11.3 -t ckan/ckan-base:2.11 -t ckan/ckan-base:2.11.3-py3.11 -t ckan/ckan-base:2.11-py3.11 ckan-2.11

docker build --build-arg=ENV=base --build-arg=CKAN_REF=master --build-arg=PYTHON_VERSION=3.10 -t ckan/ckan-base:master -t ckan/ckan-base:master -t ckan/ckan-base:master-py3.10 -t ckan/ckan-base:master-py3.10 ckan-master

docker build --build-arg=ENV=dev --build-arg=CKAN_REF=ckan-2.9.11 -t ckan/ckan-dev:2.9.11-py3.9 -t ckan/ckan-dev:2.9-py3.9 -f ckan-2.9/Dockerfile.py3.9 ckan-2.9
```
