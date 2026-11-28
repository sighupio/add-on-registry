# Compatibility Matrix

<!-- markdownlint-disable MD013 -->

| Module Version / Kubernetes Version |       1.30.X       |       1.31.X       |       1.32.X       |       1.33.X       |       1.34.x       |       1.35.x       |       1.36.x       |
| ----------------------------------- | :----------------: | :----------------: | :----------------: | :----------------: | :----------------: | :----------------: | :----------------: |
| v3.2.0                              | :white_check_mark: | :white_check_mark: |                    |                    |                    |                    |                    |
| v3.3.0                              | :white_check_mark: | :white_check_mark: | :white_check_mark: |                    |                    |                    |                    |
| v3.4.0                              | :white_check_mark: | :white_check_mark: | :white_check_mark: | :white_check_mark: |                    |                    |                    |
| v3.5.0                              | :white_check_mark: | :white_check_mark: | :white_check_mark: | :white_check_mark: |                    |                    |                    |
| v3.5.1                              | :white_check_mark: | :white_check_mark: | :white_check_mark: | :white_check_mark: | :white_check_mark: |                    |                    |
| v4.0.0                              |                    |                    |                    | :white_check_mark: | :white_check_mark: | :white_check_mark: | :white_check_mark: |

<!-- markdownlint-enable MD013 -->

- :white_check_mark: Compatible
- :warning: Has issues
- :x: Incompatible

v4.0.0 was tested on 1.33.x, 1.34.x, 1.35.x and 1.36.x with the `harbor-ha` distribution, by upgrading a v3.5.0 installation on SIGHUP Distribution v1.33.3, v1.34.3, v1.35.2 and v1.36.0. An empty cell means not tested, not known to be incompatible.


## Warning while upgrading from 3.x to 3.3.0 and beyond

From the 3.3.0 version onwards, Harbor removed support to Notary and Chartmuseum, which were included in previous releases. See [v3.3.0 Release Notes](releases/v3.3.0.md) for detailed info.
