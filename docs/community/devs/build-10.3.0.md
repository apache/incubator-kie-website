---
id: build-10.3
title: Build from source - 10.3.0 RCs
sidebar_position: 99
---

Starting with 10.3.0 the Java code lives in a single repository (`incubator-kie`) and the tooling in `incubator-kie-tools`. There is no longer a separate build for Drools, OptaPlanner, Kogito Runtimes and Kogito Apps as in 10.2.

### Environment requirements

| Tool | Version | Needed for |
|---|---|---|
| Temurin JDK | 17 (21 also works) | Java and Tools |
| Maven | 3.9.x (CI uses 3.9.16) | Java and Tools |
| Docker | 26.1.4+ | Container images, some integration tests |
| Node | 24+ | Tools |
| PNPM | 10.34.4 | Tools |
| Go | 1.26.x | Tools (upload service) |
| Helm | 3.x | Tools (Helm charts) |
| Python 3, Make, Git | any recent | Tools |

:::note
The exact versions used by the project are pinned in `devbox.json` of each repository. If in doubt, use those.
:::

:::note

If you're using a different engine for the Docker API, Cekit and other tools will require `DOCKER_HOST` to be properly set up.

If using colima:
 ```bash
 export DOCKER_HOST=unix://${HOME}/.colima/default/docker.sock
 ```

If using rancher:

 ```bash
 export DOCKER_HOST=unix://$HOME/.rd/docker.sock
 ```

:::

:::NOTE
Podman is not supported for building. Use Docker (or a Docker-API compatible engine such as colima or Rancher Desktop).
:::

### 1. Obtain the source code

The first step in building from source is to obtain and extract the source code archive. Since 10.3.0 a single archive contains the source code of both repositories (`incubator-kie` and `incubator-kie-tools`).

#### Download the source archive

Release candidates are published in the Apache dev SVN, one folder per RC. Use the following pattern to locate and download the source zip:

```bash
https://dist.apache.org/repos/dist/dev/incubator/kie/10.3.0-${rc_version}/apache-kie-10.3.0-incubating-sources.zip
```

Replace `${rc_version}` with the appropriate value. For example:

```bash
https://dist.apache.org/repos/dist/dev/incubator/kie/10.3.0-rc1/apache-kie-10.3.0-incubating-sources.zip
```

:::tip
Before building, verify signatures and checksums as described in [How to verify a release candidate](/community/devs/verify).
:::

#### Extract the source archive

Once downloaded, extract the contents of the zip file:

```bash
unzip apache-kie-10.3.0-incubating-sources.zip
```

### 2. Navigate to the source directory

```bash
cd apache-kie-10.3.0-incubating
```

The directory contains:

- BUILD
- DISCLAIMER
- LICENSE
- NOTICE
- incubator-kie
- incubator-kie-tools

The `BUILD` file has short build instructions and the tool versions for this release. We'll build the two repositories individually: first `incubator-kie`, then `incubator-kie-tools`, which resolves the Java artifacts from the local Maven repository.

### 3. Building individual components

:::note
It's recommended to clean the local `~/.m2` repository first, because its content is incorporated in some container images during the build.
:::

### 3.1. Java (Drools, Kogito, OptaPlanner, apps) - `incubator-kie`

**Environment requirements:** Temurin JDK, Maven, Docker.

**Build commands:**
```bash
cd incubator-kie
mvn clean install -DskipTests -Dfull
cd ..
```

**Produced artifacts:** JARs are installed to the local Maven repository.

### 3.2. KIE Tools - `incubator-kie-tools`

**Environment requirements:** Temurin JDK, Maven, Node, PNPM, Go, Python, Helm, Docker, Make.

**Build commands:**
```bash
cd incubator-kie-tools
git init .
git config user.name "Your Name"
git config user.email "your-email@company.com"
git add . && git commit -m "."
pnpm bootstrap && KIE_TOOLS_BUILD__runTests=false KIE_TOOLS_BUILD__buildExamples=true KIE_TOOLS_BUILD__buildContainerImages=true pnpm -r --workspace-concurrency=1 build:prod && echo 'BUILD SUCCESS! 🎉' || echo 'BUILD FAILURE ❌'
```

**Produced artifacts:**
- JARs are installed to the local Maven repository
- Images are created in the local container registry
- Binaries and final artifacts are in:
  - `packages/*/dist`
  - `examples/*/dist`


New in 10.3: the **DRL VS Code extension** is built from `packages/drl-vscode-extension`. Its `.vsix` ends up in `packages/drl-vscode-extension/dist`.

### 4. Build the Dev Deployment blank app (optional)

The Dev Deployment Quarkus blank app (and its container image) is **not provided as a convenience binary** in 10.3.0. It is built on Quarkus, which brings in Hibernate ORM (LGPL). If you use KIE Sandbox Dev Deployments, build it yourself from the sources.

**Environment requirements:** same as 3.2, with Docker (~8 GB of memory).

**Build commands** (from `incubator-kie-tools`, after step 3.1):
```bash
export KIE_TOOLS_BUILD__buildContainerImages=true
pnpm bootstrap -F @kie-tools/dev-deployment-quarkus-blank-app-image...
pnpm build:prod -F @kie-tools/dev-deployment-quarkus-blank-app-image...
```

**Produced artifacts:** the image `docker.io/apache/incubator-kie-sandbox-dev-deployment-quarkus-blank-app:main` in the local container registry.

**Test it:**
```bash
docker run -p 8080:8080 -e DEV_DEPLOYMENT__UPLOAD_SERVICE_API_KEY=dev \
  docker.io/apache/incubator-kie-sandbox-dev-deployment-quarkus-blank-app:main

# in another terminal, upload a zip with your models (DMN, BPMN, etc)
curl -X POST -F "myFile=@model.zip" 'http://localhost:8080/upload?apiKey=dev'
```

The app takes about 2 minutes to start. Once `http://localhost:8080/q/health` returns `200`, a DMN model named `Hello` is served at `POST http://localhost:8080/Hello`.

:::tip
On macOS / Apple Silicon, if you get `no match for platform in manifest`, use a buildx builder that supports `linux/amd64` (`docker buildx use desktop-linux`) and rebuild the base image. If you get `docker-credential-desktop: executable file not found`, run `export PATH="$HOME/.docker/bin:$PATH"`.
:::

To run the app without a container, see the [`dev-deployment-quarkus-blank-app` README](https://github.com/apache/incubator-kie-tools/tree/main/packages/dev-deployment-quarkus-blank-app#building-your-own-blank-app).
