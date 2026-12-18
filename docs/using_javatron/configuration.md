# Node Configuration

java-tron uses [HOCON](https://github.com/lightbend/config/blob/main/HOCON.md) configuration files. The `-c` command-line option selects a configuration name or path; java-tron can resolve it to either a filesystem file or a resource bundled in the application.

This guide explains the current configuration model, the settings most node operators need, and when a restart is required.

## Configuration files and precedence

java-tron has two bundled configuration files with different purposes:

| File | Purpose |
|---|---|
| `common/src/main/resources/reference.conf` | Provides default values and is automatically loaded as the fallback configuration. Some optional settings appear only as commented examples; to use them, explicitly set them in your own configuration file. |
| `framework/src/main/resources/config.conf` | Provides the bundled Mainnet deployment configuration and operational overrides. It is loaded when the resolved name is `config.conf` and no corresponding filesystem file exists. |

The `config.conf` template contains commonly used settings and deployment overrides; it is not an exhaustive list of supported parameters. To customize your own configuration file, consult `reference.conf`, including its comments, for parameter defaults, usage, and any deprecation notes. Supported parameters can be added to or retained in your own configuration file even when they are absent from the `config.conf` template.

Template values are not necessarily the same as fallback defaults. For example, `node.discovery.enable` and `node.discovery.persist` are `true` in `config.conf` but `false` in `reference.conf`. Deleting these overrides from your own file changes the resulting behavior.

The configuration is resolved and applied in this order:

1. The configuration name is the value passed through `-c`; if `-c` is omitted, FullNode uses the default name `config.conf`.
2. java-tron checks whether that name identifies an existing filesystem file. A relative name is resolved from the process's current working directory.
3. If the file does not exist, java-tron looks for a classpath resource with the same name. For example, `-c config.conf` can still load the `config.conf` bundled in the JAR when no filesystem `config.conf` exists.
4. If neither source exists, startup fails with a configuration-path error.
5. The selected configuration is loaded with `reference.conf` as its fallback.
6. Supported command-line parameter overrides are applied to the loaded values.
7. Platform-specific constraints are applied last.

An external configuration file, whether selected with `-c` or discovered as `./config.conf`, does **not** inherit values from the bundled `config.conf`. Therefore, a short external file may produce different behavior from the bundled configuration, even though every omitted key still receives a default from `reference.conf`.

Platform-specific constraints may override the resolved configuration. In particular, ARM64 supports only RocksDB, so java-tron forces `storage.db.engine` to `ROCKSDB` regardless of the configuration file or CLI setting.

For a production deployment, start from the current configuration template for the target network and keep its required network-specific values. The current java-tron sources are:

- [Complete defaults (`reference.conf`)](https://github.com/tronprotocol/java-tron/blob/master/common/src/main/resources/reference.conf)
- [Mainnet configuration template (`config.conf`)](https://github.com/tronprotocol/java-tron/blob/master/framework/src/main/resources/config.conf)

For Nile or another network, use the configuration template provided for that network. Peer discovery, the P2P version, seed nodes, and genesis settings must all identify the same network. See [Deploying java-tron](installing_javatron.md#network-types) for the supported network templates.

## Customize your configuration

1. Copy the configuration template for your target network to an operator-managed file.
2. If a supported parameter is not listed in the template, find its key, type, and default in `reference.conf` and add the required override to your file. You do not need to copy all of `reference.conf` or edit the file bundled inside the JAR. To use optional settings shown only in comments in `reference.conf`, explicitly set them in your own configuration file.
3. Start the node with an explicit `-c` path, as shown below, so the selected file is unambiguous.
4. Restart the node after changes and [validate the resulting behavior](#validate-a-configuration-change). Only `node.active` and `node.passive` support [dynamic configuration reload](#dynamic-configuration-reload).

For example, `vm.estimateEnergy` is supported even though it is not listed in the current `config.conf` template. To enable constant calls and Energy estimation, add or update these settings in your own file:

```hocon
vm {
  supportConstant = true
  estimateEnergy = true
}
```

This is an excerpt to merge into your network configuration, not a complete deployment file. Both settings default to `false` in `reference.conf`; removing either override restores its default.

When upgrading an existing deployment, compare and merge configuration changes as described in the [upgrade guide](../releases/upgrade-instruction.md#step-4-replace-old-files), preserving supported custom settings even when they are absent from the `config.conf` template.

### Upgrading a node that sets `crypto.engine`

- If `crypto.engine = "eckey"`, remove the setting to avoid a startup warning. No migration is required.
- If `crypto.engine = "sm2"`, the node cannot start after the upgrade. Stay on a release that supports SM2/SM3 until the migration is complete. Removing the setting does not convert your chain data or keys.

## Start a node with an external configuration

Pass the external file with `-c` and choose the node's output directory with `-d`:

```bash
java -jar FullNode.jar \
  -c /etc/java-tron/mainnet.conf \
  -d /var/lib/java-tron
```

To run a block-producing node, add `--witness`:

```bash
java -jar FullNode.jar \
  --witness \
  -c /etc/java-tron/mainnet.conf \
  -d /var/lib/java-tron
```

Command-line options override values loaded from the configuration file when both control the same behavior, subject to the platform-specific constraints described above.

HOCON accepts both nested objects and dotted keys. For example, the following is a configuration excerpt, not a complete Mainnet configuration:

```hocon
storage.db.directory = "database"

node {
  listen.port = 18888

  discovery {
    enable = true
    persist = true
  }

  http {
    fullNodeEnable = true
    fullNodePort = 8090
  }

  jsonrpc {
    httpFullNodeEnable = false
    httpFullNodePort = 8545
  }
}
```

Keep key names and value types exactly as shown in `reference.conf`. In particular, use unquoted `true` / `false` for booleans, numbers for numeric settings, quoted strings for text, and square brackets for lists.

## Conditional shutdown

To schedule a shutdown, set exactly one of `BlockHeight`, `BlockCount`, or `BlockTime` under `node.shutdown`. See [Configuring Conditional Shutdown](installing_javatron.md#configuring-conditional-shutdown) for examples, shutdown timing, and restart constraints.

## Network and peer configuration

The main peer-to-peer settings are:

| Configuration path | Purpose |
|---|---|
| `node.p2p.version` | Identifies the TRON network used by the P2P protocol. |
| `node.listen.port` | TCP port on which the node accepts P2P connections. |
| `node.discovery.enable` | Enables peer discovery. |
| `node.discovery.persist` | Persists discovered peers. |
| `node.discovery.external.ip` | Specifies a [fallback IPv4 address](connecting_to_tron.md#domain-names-in-peer-configuration) to advertise to peers. Omit the port. |
| `seed.node.ip.list` | Provides bootstrap peers. |
| `node.active` | Lists peers to which the node should actively maintain connections. |
| `node.passive` | Lists peer addresses trusted for incoming connections. |
| `node.maxConnections` | Limits the total number of peer connections. |
| `node.maxConnectionsWithSameIp` | Limits peer connections from one IP address. |

Open the P2P listen port in the host firewall when the node must accept inbound peers. If the node is behind NAT, make sure the advertised external address and port forwarding agree with the node configuration.

See [Connecting to the TRON network](connecting_to_tron.md) for discovery, seed, active, passive, IPv6, and connection-limit examples.

### Publishing a DNS node list

Set `node.dns.treeUrls` to discover peers through DNS trees. Enable `node.dns.publish` only if you [publish your own node list](connecting_to_tron.md#publishing-a-dns-node-list).

## Storage and output directories

The `-d` / `--output-directory` option selects the node's output root. `storage.db.directory` selects the database directory underneath that root. For example:

```bash
java -jar FullNode.jar -c /etc/java-tron/mainnet.conf -d /data/fullnode
```

```hocon
storage {
  db.engine = "LEVELDB"
  db.sync = false
  db.directory = "database"
}
```

With this example, the default database location is under `/data/fullnode/database`. Use a different `-d` directory for every java-tron process on the same machine. Do not point two running processes at the same database.

The `storage.properties` list can assign a separate path and LevelDB tuning values to individual databases. Each entry requires a `name`; its `path` applies to both LevelDB and RocksDB, while `blockSize`, `writeBufferSize`, `cacheSize`, and `maxOpenFiles` apply only to LevelDB.

See [Database Configuration](../architecture/database.md) before changing the database engine or performance settings. For operational data handling, see [Backup and Restore](backup_restore.md) and [Node Maintenance Tool](toolkit.md).

## API services and ports

The following defaults come from `reference.conf`. An external configuration can override each enable switch and port.

| Service | Enable switch | Port setting | Default |
|---|---|---|---|
| FullNode HTTP | `node.http.fullNodeEnable` | `node.http.fullNodePort` | Enabled, `8090` |
| Solidity HTTP | `node.http.solidityEnable` | `node.http.solidityPort` | Enabled, `8091` |
| PBFT HTTP | `node.http.PBFTEnable` | `node.http.PBFTPort` | Enabled, `8092` |
| FullNode gRPC | `node.rpc.enable` | `node.rpc.port` | Enabled, `50051` |
| Solidity gRPC | `node.rpc.solidityEnable` | `node.rpc.solidityPort` | Enabled, `50061` |
| PBFT gRPC | `node.rpc.PBFTEnable` | `node.rpc.PBFTPort` | Enabled, `50071` |
| FullNode JSON-RPC | `node.jsonrpc.httpFullNodeEnable` | `node.jsonrpc.httpFullNodePort` | Disabled, `8545` |
| Solidity JSON-RPC | `node.jsonrpc.httpSolidityEnable` | `node.jsonrpc.httpSolidityPort` | Disabled, `8555` |
| PBFT JSON-RPC | `node.jsonrpc.httpPBFTEnable` | `node.jsonrpc.httpPBFTPort` | Disabled, `8565` |
| Admin HTTP | `node.admin.http.enable` | `node.admin.http.port` | Disabled, `127.0.0.1:8575` |
| Admin IPC | `node.admin.ipc.enable` | — | Disabled |

Admin HTTP has no built-in authentication. Keep `node.admin.http.listenAddress` on loopback unless you enforce external access controls. See [Admin JSON-RPC](admin_rpc.md) for setup.

The `WalletExtension` gRPC service has been removed. If your configuration still sets `node.walletExtensionApi`, the node logs a warning and ignores the setting.

Request and message size limits are configured independently:

- `node.http.maxMessageSize` controls HTTP request bodies.
- `node.rpc.maxMessageSize` controls gRPC request messages.
- `node.jsonrpc.maxMessageSize` limits public JSON-RPC, Admin HTTP, and Admin IPC requests.
- `node.jsonrpc.maxBatchSize`, `maxResponseSize`, and filter limits constrain JSON-RPC workloads.

### Connection limits

When an HTTP server reaches `node.maxHttpConnectNumber` (default `50`), it closes connections that remain idle for 10 seconds. Time spent processing a request does not count as idle.

The following gRPC settings apply per connection. A negative value for any of these five settings prevents startup.

| Setting under `node.rpc` | Default | Behavior |
|---|---:|---|
| `maxConcurrentCallsPerConnection` | `100` | Maximum concurrent calls. Set a larger positive value for more calls. `0` selects the default. |
| `maxConnectionIdleInMillis` | `60000` | Idle timeout in milliseconds. `0` disables the timeout. |
| `maxConnectionAgeInMillis` | `0` | Maximum connection age in milliseconds. `0` allows connections of any age. |
| `maxRstStream` | `1000` | Maximum `RST_STREAM` frames per window. `0` selects the default. |
| `secondsPerWindow` | `5` | Window duration in seconds. `0` selects the default. |

### JSON field names and API access

Use protobuf field names in HTTP JSON requests and in ABI JSON embedded in JSON-RPC requests. If older clients use numeric aliases (`1` through `9`), set `node.allowNumericFieldAlias` to `true` and restart the node. The default is `false`.

Use `node.disabledApi` to disable selected HTTP, gRPC, or PBFT methods. It does not disable JSON-RPC methods. To disable a public JSON-RPC service, turn off the corresponding `node.jsonrpc.*Enable` switch. For administrative services, use the switches under `node.admin`.

Do not expose administrative or transaction-building APIs directly to an untrusted network. Restrict listening access with host or network controls, and place public services behind an appropriately configured gateway when necessary. See the [HTTP API](../api/http/index.md) and [JSON-RPC API](../api/json-rpc/index.md) guides for protocol-specific behavior.

## TVM and constant-call configuration

TVM simulation and Energy-estimation behavior is configured under `vm`:

| Configuration path | Default | Purpose |
|---|---:|---|
| `vm.supportConstant` | `false` | Enables read-only constant-contract execution. |
| `vm.maxEnergyLimitForConstant` | `100000000` | Maximum Energy available to one constant call. Values below 3,000,000 are raised to that minimum during configuration binding. |
| `vm.estimateEnergy` | `false` | Enables the dedicated `estimateenergy` implementation. |
| `vm.estimateEnergyMaxRetry` | `3` | Maximum retries while estimating Energy; values are constrained to the range 0–10. |
| `vm.constantCallTimeoutMs` | `0` | Optional execution deadline, in milliseconds, for calls routed through the constant-call path. |
| `vm.vmTrace` | `false` | Enables TVM trace output. |

`vm.constantCallTimeoutMs = 0` preserves the original behavior, in which a
constant call uses the network's `MAX_CPU_TIME_OF_ONE_TX` limit. A positive
value sets a constant-call-only deadline in milliseconds. Negative values, or
values too large to convert safely to the VM's microsecond deadline, cause
configuration loading to fail. The deadline is not enforced in debug mode or
by a standalone SolidityNode. Constant calls sent to a FullNode's
`/walletsolidity` endpoints are still subject to the deadline.

The setting applies to constant-call execution across HTTP, gRPC, and
JSON-RPC, including
[`/wallet/triggerconstantcontract`](../api/http/smart-contract/triggerconstantcontract.md),
[`/wallet/triggersmartcontract`](../api/http/smart-contract/triggersmartcontract.md)
when an ABI `view`/`pure` function is dispatched to the constant-call path,
[`/wallet/estimateenergy`](../api/http/smart-contract/estimateenergy.md),
[`eth_call`](../api/json-rpc/smart-contract/eth_call.md), and
[`eth_estimateGas`](../api/json-rpc/smart-contract/eth_estimateGas.md).

For production nodes, use `vm.constantCallTimeoutMs` when complex read-only
calls need more time. Changes to these `vm` settings require a process restart;
they are not part of dynamic configuration reload.

## Rate limiting

API limits are configured under `rate.limiter`:

- `rate.limiter.http` defines per-servlet HTTP rules.
- `rate.limiter.rpc` defines per-method gRPC rules.
- `rate.limiter.global.qps` limits total HTTP and gRPC requests.
- `rate.limiter.global.ip.qps` limits requests from one source IP.
- `rate.limiter.global.api.qps` supplies the default per-endpoint limit.
- `rate.limiter.apiNonBlocking` selects non-blocking or blocking permit acquisition.

When `rate.limiter.apiNonBlocking` is `true`, all strategies, including `GlobalPreemptibleAdapter`, reject requests immediately if no permit is available. When it is `false`, QPS and per-IP QPS strategies block until a token becomes available, while `GlobalPreemptibleAdapter` waits for a concurrency permit for at most two seconds before rejecting the request.

P2P message limits are separate and live under `rate.limiter.p2p`.

## Block production credentials

A node started with `-w` or `--witness` needs access to the block producer's signing key. Use `localwitnesskeystore` to load an encrypted keystore. The plaintext options `localwitness` and `-p` (`--private-key`) are deprecated. A witness node logs a warning at startup if it uses either option.

Restrict the configuration and keystore files to the node's operating-system user, do not commit secrets to source control, and do not reuse a production key in test environments. See [Starting a Block Production Node](installing_javatron.md#starting-a-block-production-node) and [Specifying the private key with a keystore](installing_javatron.md#specifying-super-representative-account-private-key-using-keystore-password).

## Block production backup

Use `node.backup` to configure master-slave mode for multiple block-producing FullNodes using the same witness account. See [Master-Slave Mode for Block Production FullNodes](installing_javatron.md#master-slave-mode-for-block-production-fullnodes) for configuration details and deployment examples.

## Event subscription and monitoring

Event delivery is controlled by `event.subscribe`. Its settings select the native queue or event plugin, the plugin path or target server, and the enabled trigger topics. See [Event Subscription](../architecture/event.md) for a complete setup.

Prometheus monitoring is configured under `node.metrics.prometheus`. It is disabled by default. When enabled, it listens on port `9527` by default; the listening port can be changed through `node.metrics.prometheus.port`:

```hocon
node.metrics {
  prometheus {
    enable = true
    port = 9527
  }
}
```

The deprecated `node.metricsEnable` setting is separate from the Prometheus switch. It enables legacy Dropwizard metrics collection and registers the gRPC `Monitor` service (`GetStatsInfo`).

Starting with GreatVoyage-v4.8.2, the InfluxDB reporter is no longer supported. `node.metrics.storageEnable` and the entire `node.metrics.influxdb` block are no longer used and can be removed from your configuration.

See [Node Monitoring](metrics.md) for metric descriptions, collection, PromQL examples, and dashboard instructions.

## Dynamic configuration reload

Dynamic reload is disabled by default:

```hocon
node.dynamicConfig {
  enable = true
  checkInterval = 600
}
```

`checkInterval` is measured in seconds. Use this feature with an on-disk configuration file, either selected through `-c` or discovered as `./config.conf`, because the reload service watches the selected file for modification.

Currently, a dynamic reload applies only changes to `node.active` and `node.passive`. Other settings, including ports, storage, API switches, rate limits, and `node.fastForward`, require a process restart. The successful reload messages use the `DEBUG` level and are hidden by the default `INFO` level of the `app` logger. After editing the file, enable `DEBUG` logging for the `app` logger to see the reload messages, or verify the updated peer connections through the node's runtime state.

If a reload fails, the node logs the error and continues checking the file. Correct the configuration and save it again. The node retries only when it detects a newer modification time.

## Validate a configuration change

Before applying a configuration in production:

1. Keep a recoverable copy of the last known-good file.
2. Check HOCON braces, commas, list syntax, key spelling, and value types.
3. Confirm that the file belongs to the intended network and contains the required network-specific overrides.
4. Confirm that every configured listening port is available and permitted by the firewall.
5. Start or restart the node and review `logs/tron.log` for configuration, binding, database, and peer-connection errors.
6. Verify block synchronization and each API that is intended to be exposed.

If a configuration edit appears to have no effect, first confirm which source was selected: the explicit `-c` path, an implicit `./config.conf`, or the bundled `config.conf`. Then restart the node unless the changed key is one of the two peer lists supported by dynamic reload.
