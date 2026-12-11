# MCP VictoriaLogs

Role to install and configure [mcp-victorialogs](https://github.com/VictoriaMetrics/mcp-victorialogs). Installs by using binary from Github releases.

## Parameters

The following table lists the configurable parameters of the roles and their default values.

| Parameter                                       | Description                                                                                                                | Default                                                                                               |
|-------------------------------------------------|----------------------------------------------------------------------------------------------------------------------------|-------------------------------------------------------------------------------------------------------|
| mcp_victorialogs_repo_url                       | Repository to use for download.                                                                                            | `https://github.com/VictoriaMetrics/mcp-victorialogs`                                                 |
| mcp_victorialogs_version                        | mcp-victorialogs version, or `latest` to resolve the newest GitHub release                                                 | `v1.11.0`                                                                                             |
| mcp_victorialogs_service_name                   | Name of the installed system service                                                                                       | `mcp-victorialogs`                                                                                    |
| mcp_victorialogs_download_url                   | URL to download archive                                                                                                    | `{{ mcp_victorialogs_repo_url }}/releases/download/{{ mcp_victorialogs_version }}/mcp-victorialogs_Linux_{{ mcp_victorialogs_arch }}.tar.gz` |
| mcp_victorialogs_system_user                    | User to run mcp-victorialogs                                                                                               | `mcp-victorialogs`                                                                                    |
| mcp_victorialogs_system_group                   | Group for user of mcp-victorialogs                                                                                         | `{{ mcp_victorialogs_system_user }}`                                                                  |
| mcp_victorialogs_bin_dir                        | Location for binary file                                                                                                   | `/usr/local/bin`                                                                                      |
| mcp_victorialogs_install_download_to_control    | Whether use control or remote host to download installation archive                                                        | false                                                                                                 |
| mcp_victorialogs_ansible_no_log                 | Hide output (including `--diff`) of tasks that render files which may contain secrets. Falls back to `vm_ansible_no_log`, which sets it for all roles at once | `true`                                                                                                |
| mcp_victorialogs_exec_start_post                | Post start hook for systemd unit.                                                                                          | `""`                                                                                                  |
| mcp_victorialogs_exec_stop                      | Stop command for systemd unit.                                                                                             | `""`                                                                                                  |
| mcp_victorialogs_systemd_protect_home           | Configure Systemd home protection. See https://www.freedesktop.org/software/systemd/man/systemd.exec.html#ProtectHome=     | `"yes"`                                                                                               |
| mcp_victorialogs_service_env                    | Dict of environment variables for mcp-victorialogs                                                                         | See [defaults](defaults/main.yml)                                                                     |
| mcp_victorialogs_service_env_data_file          | Env file rendered from `mcp_victorialogs_service_env`. Re-rendered on every run, so manual edits are overwritten.          | `/etc/default/{{ mcp_victorialogs_service_name }}.env`                                                |
| vm_proxy_http                                   | Sets environment for downloading archive                                                                                   | `""`                                                                                                  |
| vm_proxy_https                                  | Sets environment for downloading archive                                                                                   | `""`                                                                                                  |

## Configuration

mcp-victorialogs is configured with environment variables only, see the [upstream docs](https://github.com/VictoriaMetrics/mcp-victorialogs#configuration). The role renders `mcp_victorialogs_service_env` into an env file with mode `0600`. List values are joined with `,`. Setting the variable replaces the whole default dict. Values must be set (not null), single-line and must not contain a single quote, and keys must match `^[A-Za-z_][A-Za-z0-9_]*$`. The role checks this before it changes the host.

```yaml
mcp_victorialogs_service_env:
  VL_INSTANCE_ENTRYPOINT: "http://victorialogs:9428"
  MCP_SERVER_MODE: "http"
  MCP_LISTEN_ADDR: "0.0.0.0:8081"
  MCP_AUTH_TOKEN: !vault |
    $ANSIBLE_VAULT;1.1;AES256
    ...
```

`MCP_SERVER_MODE` must be `http` or `sse`. The role checks this before it changes the host.

For a custom CA, set `VL_INSTANCE_CA_CERT` as a single line with the PEM line breaks written as literal `\n`, or set `VL_INSTANCE_CA_CERT_FILE` to a PEM file that you place on the host yourself (the role does not copy it). Do not set both, because upstream refuses to start.

The default listen address is `0.0.0.0:8081`, so set `MCP_AUTH_TOKEN` to require a bearer token on `/mcp`. Keep secrets as Ansible Vault values.

Versions older than `v1.10.0` have no `--version` flag, so the role re-downloads them on every run.
