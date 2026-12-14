# Giant Swarm Issues and Resources

This repository exists exclusively for internal issues as well as documentation and communication.

## Repository Overview

The `content` folder of this repository is served using the static site generator [HUGO](https://gohugo.io/) docs page.
It is set up with the [Google docsy](https://github.com/google/docsy) theme and served at [https://intranet.giantswarm.io/](https://intranet.giantswarm.io/).

For more information on how to add / edit content in Intranet as well as information about the deployment and testing locally checkout [Intranet FAQ](https://github.com/giantswarm/giantswarm/blob/main/content/docs/intranet-faq/_index.md) page.
The full documentation about Docsy is available at https://www.docsy.dev/docs/.

**Note:** Project boards can be found on the [organization level](https://github.com/orgs/giantswarm/projects).

## Running Locally

If you want to run the intranet on your local machine you have 2 possibilities, either using [Hugo](#running-locally-with-hugo) or [Docker](#running-locally-with-docker). Note that running with Hugo is usually faster than using Docker, also none of those options will allow you to use the Search functionality.

### Running locally with Hugo

In order to run locally with Hugo it is required to have [Hugo](https://gohugo.io/installation/) (extended edition) and [npm](https://docs.npmjs.com/downloading-and-installing-node-js-and-npm) (Node.js 20 or later) installed. You can then run the following command:

```
make run-hugo
```

The initial build may take a few minutes to complete. Once a similar output as below is shown, the server is running, navigate to `http://localhost:8081` in your web browser.

```
$ make run-hugo
...
Web Server is available at //localhost:8081/ (bind address 127.0.0.1)
Press Ctrl+C to stop
```

`make run-hugo` runs `./run-dev-server-with-merge.sh`, which merges in the public [handbook](https://github.com/giantswarm/handbook) like the deployed intranet: the menu structure and some pages come from there. It watches `content/` for changes. On macOS, install [fswatch](https://github.com/emcrespo/fswatch) (`brew install fswatch`) to pick up changes immediately, otherwise they are merged every 7 seconds. To use a local handbook checkout instead of cloning it, run `make run-hugo HANDBOOK_DIR=../handbook`.

If you only need a quick look at the content of this repository, `make run-hugo-no-handbook` skips the merge. Menus and some pages then differ from the deployed intranet.

### Running locally with Docker

In order to run locally with Docker it is required to have [Docker Compose v2](https://docs.docker.com/compose/install) (`docker compose`) installed. You can then run the following command:

```
make run-docker
```

The initial build may take a few minutes to complete. Once a similar output as below is shown, the server is running, navigate to `http://localhost:8081` in your web browser.

```
$ make run-docker
...
hugo            | Built in 75972 ms
hugo            | Environment: "development"
hugo            | Serving pages from disk
hugo            | Running in Fast Render Mode. For full rebuilds on change: hugo server --disableFastRender
hugo            | Web Server is available at //localhost:1313/ (bind address 0.0.0.0)
hugo            | Press Ctrl+C to stop
```

You can also choose to run it using [Podman](https://podman.io/docs/installation):

```
make run-docker DOCKER_COMPOSE="podman compose"
```

## Notes for Mac M1/M2 users

The docker build takes an unusually long time to perform the Hugo build step, likely due to platform emulation, and can take about 10 minutes before the website is running when performing `make run-docker` for the first time. Subsequent runs can still take about 5 minutes to build the pages.

It is recommended to run the site using `make run-hugo` on your local machine, rather than Docker.
