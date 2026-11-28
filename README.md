<h1 align="center">
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/sighupio/distribution/refs/heads/main/docs/assets/white-logo.png">
  <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/sighupio/distribution/refs/heads/main/docs/assets/black-logo.png">
  <img alt="Shows a black logo in light color mode and a white one in dark color mode." src="https://raw.githubusercontent.com/sighupio/distribution/refs/heads/main/docs/assets/white-logo.png">
</picture><br/>
  Registry Add-On Module
</h1>

![Release](https://img.shields.io/github/v/release/sighupio/add-on-registry?label=Latest%20Release)
![License](https://img.shields.io/github/license/sighupio/add-on-registry?label=License)
![Slack](https://img.shields.io/badge/slack-@kubernetes/fury-yellow.svg?logo=slack&label=Slack)

<!-- <SD-DOCS> -->

**Registry Add-On Module** provides all components necessary to deploy a container registry on top of Kubernetes based on the [Harbor project][harbor-site] for the [SIGHUP Distribution (SD)][kfd-repo].

If you are new to SD please refer to the [official documentation][sd-docs] on how to get started with SD.

## Packages

Registry Add-On Module provides the following packages:

| Package                  | Version   | Description                                                                                                                                                          |
| ------------------------ | --------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| [Harbor](katalog/harbor) | `v2.15.5` | Harbor is an open-source container image registry that secures images with role-based access control, scans images for vulnerabilities, and signs images as trusted. |

Click on each package to see its full documentation.

## Compatibility

| Kubernetes Version |   Compatibility    | Notes                                         |
| ------------------ | :----------------: | --------------------------------------------- |
| `1.33.x`           | :white_check_mark: | Tested on SIGHUP Distribution v1.33.3.        |
| `1.34.x`           | :white_check_mark: | Tested on SIGHUP Distribution v1.34.3.        |
| `1.35.x`           | :white_check_mark: | Tested on SIGHUP Distribution v1.35.2.        |
| `1.36.x`           | :white_check_mark: | Tested on SIGHUP Distribution v1.36.0.        |

The table shows the versions the latest release of the module was tested on. Check the [compatibility matrix][compatibility-matrix] for the complete list of all supported versions.

## Usage

### Prerequisites

| Tool                        | Version   | Description                                                                                                                                                    |
| --------------------------- | --------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| [kustomize][kustomize-repo] | `>=5.6.0` | Packages are customized using `kustomize`. To learn how to create your customization layer with `kustomize`, please refer to the [repository][kustomize-repo]. |

All packages in this repository have the following dependencies, for package specific dependencies, please visit the single package's documentation:

### Deployment

1. Download the Kustomize distribution that you want to install:

    ```bash
    ADD_ON_REGISTRY_DISTRIBUTION="full-harbor" # or "harbor-ha"
    ADD_ON_REGISTRY_VERSION=v4.0.0 # check the latest version
    kustomize localize "https://github.com/sighupio/add-on-registry//katalog/harbor/distributions/${ADD_ON_REGISTRY_DISTRIBUTION}?ref=${ADD_ON_REGISTRY_VERSION}" vendor
    ```

2. Inspect the download packages under `./vendor/katalog/registry/harbor`.

3. Define a `kustomization.yaml` that includes the `./vendor/katalog/registry/harbor/distributions/<your desired distribution>` directory as resource.

    ```yaml
    resources:
    - ./vendor/katalog/registry/harbor/distributions/<your desired distribution>
    ```

4. Apply the necessary patches. You can see some examples in the [examples directory](examples/).

5. To deploy the packages to your cluster, execute:

```bash
kustomize build . | kubectl apply -f -
```

### Upgrading

Always read the release notes of the module version you are installing (`docs/releases/`): they list the breaking changes and the steps that are specific to that version. Check also the [Upgrade Guide](https://goharbor.io/docs/latest/administration/upgrade/) from Harbor, and make sure that the version you are currently running can be upgraded to the one you want to install: Harbor documents the migration from the last few minor versions only (v2.15 from v2.12.0 and later).

> [!WARNING]
>
> *Always* backup your data before attempting an upgrade! Harbor's database schema cannot be downgraded: the backup is the only way back.

The `Core` component of Harbor automatically runs the needed Database migrations when it starts. There are two ways to deploy a new module version:

**With a short downtime** (recommended):

1. Scale down to zero what writes to the database: `kubectl scale deploy -n registry core jobservice exporter --replicas 0`. From here Harbor is down until step 3 is done.
2. Back up the database.
3. Download the new module's version and apply the `kustomize` project: it also brings the replicas back. Wait for the `core` Pods to be ready. When several start together, one migrates the database and the others wait for it: its log says `The database has been migrated successfully`.

**Rolling**: download the new module's version and apply the `kustomize` project. The Deployments roll one Pod at a time, the first new `core` Pod migrates the database, and Pods of the old and of the new version serve together until the rollout is done. Harbor does not document this as supported; use it only when the release notes of the version say that it was tested.

After the upgrade check the version (`curl -s https://<your Harbor>/api/v2.0/systeminfo | jq .harbor_version` as an authenticated user) and the health of all the components (`/api/v2.0/health`).

### Monitoring

The Registry Module also includes metrics and dashboards for Harbor's components.

You can monitor the status of Harbor from the provided Grafana Dashboards. Here are some screenshots:

<!-- markdownlint-disable MD033 -->
<a href="docs/images/screenshots/harbor-general-info.png"><img src="docs/images/screenshots/harbor-general-info.png" width="250"/></a>
<a href="docs/images/screenshots/harbor-general-metrics.png"><img src="docs/images/screenshots/harbor-general-metrics.png" width="250"/></a>
<a href="docs/images/screenshots/harbor-core-metrics.png"><img src="docs/images/screenshots/harbor-core-metrics.png" width="250"/></a>
<a href="docs/images/screenshots/harbor-jobservice-metrics.png"><img src="docs/images/screenshots/harbor-jobservice-metrics.png" width="250"/></a>
<a href="docs/images/screenshots/harbor-registry-metrics.png"><img src="docs/images/screenshots/harbor-registry-metrics.png" width="250"/></a>
<!-- markdownlint-enable MD033 -->

> click on each screenshot for the full screen version

The following set of alerts is included:

| Alert Name                            | Summary                                      | Description                                                                       |
| ------------------------------------- | -------------------------------------------- | --------------------------------------------------------------------------------- |
| HarborCoreIsDown                      | Harbor Core Is Down                          | [High]: Check the `core` Deployment as it may be down                             |
| HarborDatabaseIsDown                  | Harbor Database Is Down                      | [High]: Check the connection with the Database                                    |
| HarborRegistryIsDown                  | Harbor Registry Is Down                      | [High]: Check the `registry` Deployment as it may be down                         |
| HarborRedisIsDown                     | Harbor Redis Is Down                         | [High]: Check the connection with Redis                                           |
| HarborTrivyIsDown                     | Harbor Trivy Is Down                         | [High]: Check the `trivy` StatefulSet as it may be down                           |
| HarborJobServiceIsDown                | Harbor JobService Is Down                    | [High]: Check the `jobService` Deployment as it may be down                       |
| ProjectQuotaIsRaisingTheLimit         | Project Quota Is Raising The Limit           | [High]: Projects are exhausting the global quota                                  |
| Harborp99latencyishigherthan10seconds | Harbor p99 latency is higher than 10 seconds | [Medium]: Registry's response latencies are higher than usual                     |
| HarborErrorRateisHigh                 | Harbor Error Rate is High                    | [Medium]: Registry's error rate in responses is higher than usual                 |

### Examples

You can check out the examples we prepared about customiizing the Registry Add-On Module:

| Example                               | Description                                                                                                |
| ------------------------------------- | ---------------------------------------------------------------------------------------------------------- |
| [full-harbor](./examples/full-harbor) | Full in-cluster Harbor Installation.                                                                       |
| [harbor-ha](./examples/harbor-ha)     | Full Harbor installation in HA, using external Database engine and Redis instances instead of the provided ones. |

If you need to migrate your deployment type from `full-harbor` to `harbor-ha`, you can read the [Harbor Full to HA Migration Guide](./docs/operations/full-to-ha-migration.md).

<!-- Links -->
[harbor-site]: https://goharbor.io/
[furyctl-repo]: https://github.com/sighupio/furyctl
[kfd-repo]: https://github.com/sighupio/distribution
[kustomize-repo]: https://github.com/kubernetes-sigs/kustomize
[sd-docs]: https://docs.sighup.io
[compatibility-matrix]: https://github.com/sighupio/add-on-registry/blob/master/docs/COMPATIBILITY_MATRIX.md

<!-- </SD-DOCS> -->

<!-- <FOOTER> -->

## Contributing

Before contributing, please read first the [Contributing Guidelines](docs/CONTRIBUTING.md).

### Reporting Issues

In case you experience any problem with the module, please [open a new issue](https://github.com/sighupio/add-on-registry/issues/new/choose).

## License

This module is open-source and it's released under the following [LICENSE](LICENSE)

<!-- </FOOTER> -->
