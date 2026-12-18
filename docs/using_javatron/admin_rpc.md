# Admin JSON-RPC

FullNode operators can inspect connections, manage active peers, and block IP addresses without restarting the node. The admin methods use a Unix domain socket (IPC) or a dedicated HTTP endpoint at `POST /admin`. Both are disabled by default and work independently of the [public JSON-RPC API](../api/json-rpc/index.md) at `/jsonrpc`.

Use IPC for local administration. Enable only the transport you need in your [node configuration](configuration.md) and restart the node to apply the change.

## Connect over IPC

```hocon
node.admin.ipc {
  enable = true
  socketDirectory = ""
}
```

Leave `socketDirectory` empty to use the node's output directory, or specify the absolute path to an existing directory on a POSIX filesystem. Only the node user or a trusted administrator should control this directory.

The node creates `<socket-root>/ipc` at startup. This subdirectory must not already exist. The full path `<socket-root>/ipc/<pid>.sock` must fit in 100 encoded bytes.

Run the following command as the node user. Set `SOCKET` to the path shown after `IpcService started, listening on` in [the node log](logging.md). The path can change after a restart.

```bash
SOCKET=/srv/tron/output-directory/ipc/12345.sock
java -jar FullNode.jar --attach "$SOCKET" --exec "admin_listActivePeers text"
```

The command lists connected peers and their sync status. Omit the IPC display option `text` for JSON output.

For an interactive session, run `java -jar FullNode.jar --attach "$SOCKET"`. Enter `help` to list commands and `exit` to quit. `--exec` requires `--attach`, which cannot be combined with `-c` or `--config`.

### If the IPC directory already exists

If a leftover `ipc` directory prevents startup, pause automatic restarts and verify that no running node uses the directory named in the error. Remove only confirmed stale sockets and the empty `ipc` directory. Restart the node and verify the connection before resuming automatic restarts. Never delete `ipc` unconditionally in a startup script.

## Connect over HTTP

!!! warning "Admin HTTP has no built-in authentication"
    Keep the default loopback address. Anyone who can reach this endpoint can change peer connections and the persistent blocklist. If remote access is necessary, restrict it to a trusted management network and enforce access control outside java-tron.

```hocon
node.admin.http {
  enable = true
  listenAddress = "127.0.0.1"
  port = 8575
  virtualHosts = ["localhost"]
}
```

`virtualHosts` limits HTTP hostnames but does not authenticate clients. IP addresses such as `127.0.0.1` are also accepted.

Use this read-only request to list connected peers.

```bash
curl -sS http://127.0.0.1:8575/admin \
  -H 'Content-Type: application/json' \
  --data '{"jsonrpc":"2.0","id":1,"method":"admin_listActivePeers","params":[]}'
```

## Choose a peer operation

Use an IP literal and port for `endpoint`, such as `192.0.2.10:18888` or `[2001:db8::1]:18888`. To disconnect an existing peer, use the `remoteAddress` returned by `admin_listActivePeers`. For `ip`, supply only an IPv4 or IPv6 literal.

In the IPC console, type the argument after the command. In a JSON-RPC request, put the argument in the `params` array. Neither IPC nor Admin HTTP supports batch requests.

| Method | Argument | Effect |
|---|---|---|
| `admin_listActivePeers` | None | Lists current inbound and outbound connections, counts, and sync statistics. |
| `admin_addPeer` | `endpoint` | Adds a target for outbound connections without granting trust. Returns `success: false` if the IP is on the blocklist. |
| `admin_removePeer` | `endpoint` | Removes the target from the active set and disconnects the matching endpoint. |
| `admin_disconnectPeer` | `endpoint` | Closes all connections matching the specified IP and port. The active set stays unchanged, so the peer can reconnect. |
| `admin_blockIp` | `ip` | Disconnects existing P2P TCP connections to the IP and blocks new inbound and outbound P2P TCP connections across restarts. UDP discovery and API traffic are unaffected. |
| `admin_unblockIp` | `ip` | Removes the persistent block. |
| `admin_listBlockedIps` | None | Lists each blocked `ip` and its `blockedAtMillis` timestamp in Unix milliseconds. |

Adding or removing a target changes the running node only. Edit [`node.active`](connecting_to_tron.md#active-connection-active-peers) for changes that must survive a restart. Adding a peer to `node.active` also makes its IP address trusted for inbound connections. `admin_removePeer` does not revoke that trust.

When `node.dynamicConfig.enable = true`, use the configuration file for all additions and removals. Both `admin_addPeer` and `admin_removePeer` return `success: false` in that mode.

The blocklist holds up to 10,000 IP addresses. At that limit, `admin_blockIp` returns `success: false` for a new IP.

## Interpret the response

- **HTTP or a custom IPC client** — Check for a JSON-RPC `error` even on HTTP 200. If a state-changing operation returns a `result`, check `result.success` and read `result.errorMessage` on failure.
- **FullNode `--exec`** — Check the exit status before parsing output. In JSON mode, the client prints only the contents of `result` on success. On failure, including `success: false`, it writes the reason to stderr and exits with status `1`. After a timeout, check the current state before retrying.

`changed` indicates whether the active set or blocklist changed. Check `disconnectedCount` separately. Disconnecting a peer can close a connection while leaving `changed` false.
