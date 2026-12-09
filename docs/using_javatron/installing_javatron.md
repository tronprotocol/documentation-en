# Deploying a java-tron Node

This document guides developers on how to deploy a TRON java-tron node on `Linux` or `macOS` operating systems.

Currently, a java-tron node supports running on both x86_64 and arm64 architectures(Support for the arm64 architecture starts from version 4.8.1). JDK support varies by architecture:

- On x86_64 architecture, currently only Oracle JDK 8 is supported.
- On arm64 architecture, currently only JDK 17 is supported.


## Hardware Configuration Requirements

The minimum hardware configuration required to run a java-tron node is as follows:

* **CPU**: 8 Cores
* **Memory**: 16 GB
* **SSD**: 4 TB+ NVMe SSD
* **Network Bandwidth**: 100 Mbps

The recommended configuration is:

* **CPU**: 16 Cores
* **Memory**: 32 GB RAM
* **SSD**: 4 TB+ NVMe SSD
* **Network Bandwidth**: 100 Mbps

For a Super Representative (SR) node acting as a **block production node**, the recommended configuration is:

* **CPU**: 32 Cores
* **Memory**: 64 GB
* **SSD**: 4 TB+ NVMe SSD
* **Network Bandwidth**: 100 Mbps


## Obtaining the java-tron Client

You can directly download the official pre-built FullNode.jar and Toolkit.jar binaries from the [java-tron GitHub Releases page]((https://github.com/tronprotocol/java-tron/releases)), or compile the source code yourself. When downloading pre-built binaries for production, always download the matching .sig signature files from the same release and verify their GPG signatures before deployment.[here]

### Prerequisites Before Compiling java-tron
Before compiling java-tron, make sure you have:

- Operating system: `Linux` or `macOS` (`Windows` is not supported).
- Git and correct JDK version installed based on your CPU architecture.

Step 1: Verify Git is installed

If Git is not installed, download it from [https://git-scm.com/downloads](https://git-scm.com/downloads).

```bash
git --version
```

Step 2: Check your CPU architecture and install the correct JDK

```bash
uname -m
```

- If your architecture is `x86_64` (Intel/AMD 64-bit):

    - Install Java SE 8 (Oracle JDK 8): [https://www.oracle.com/java/technologies/javase/javase8-archive-downloads.html](https://www.oracle.com/java/technologies/javase/javase8-archive-downloads.html)
    - Verify:
    ```bash
    java -version
    ```
    The output should show a version starting with `1.8`.

- If your architecture is `arm64` or `aarch64` (Apple Silicon / ARM servers):

    - Install Java SE 17 (JDK 17): [https://www.oracle.com/java/technologies/downloads/#java17](https://www.oracle.com/java/technologies/downloads/#java17)
    - Verify:
    ```bash
    java -version
    ```
    The output should show a version starting with `17`.

### Compiling java-tron Source Code

1. Clone the repo and switch to the `master` branch:
    ```
    git clone https://github.com/tronprotocol/java-tron.git
    git checkout -t origin/master
    cd java-tron
    ```
2. Then, run the following commands to build java-tron:
    ```
    ./gradlew clean build -x test
    ```
    * The parameter `-x test` indicates skipping the execution of test cases. You can remove this parameter to execute test code during compilation, but this will extend the compilation time.
    * If you encounter `DependencyVerificationException` during the build, refresh dependencies and regenerate verification metadata:
      ```
      ./gradlew clean build -x test --refresh-dependencies
      ```
    * After compilation is complete, the `FullNode.jar` file will be generated in the `java-tron/build/libs/` directory.

## Starting a java-tron Full Node
A full node acts as a gateway to the TRON network, exposing comprehensive interfaces via HTTP and RPC APIs. Through these endpoints, clients may execute asset transfers, deploy smart contracts, and invoke on-chain logic. It must join a TRON network to participate in the network's consensus and transaction processing.

Configuration Rules:

Always start from the full network template (config.conf for Mainnet, config-nile.conf for Nile). Omitted parameters fall back strictly to the internal reference.conf inside FullNode.jar, not Mainnet defaults.

Never copy bootstrap IPs from seed.node.ip.list into node.active. Reserve node.active and node.passive strictly for dedicated, verified peers.

### Network Types

The TRON network is mainly divided into:

- **Main Network (Mainnet)**  
  The primary public blockchain where real value (TRX, TRC-20 tokens, etc.) is transacted, secured by a massive decentralized network.

- **[Nile Test Network (Testnet)](https://nileex.io/)**  
  A forward-looking testnet where new features and governance proposals are launched first for developers to experience. Consequently, its codebase is typically ahead of the Mainnet.

- **[Shasta Testnet](https://shasta.tronex.io/)**  
  Closely mirrors the Mainnet’s features and governance proposals. Its network parameters and software versions are kept in sync with the Mainnet, providing developers with a highly realistic environment for final testing.

- **Private Networks**  
  Customized TRON networks set up by private entities for testing, development, or specific use cases.

Network selection is performed by specifying the appropriate configuration file upon full-node startup. Mainnet configuration: [config.conf](https://github.com/tronprotocol/java-tron/blob/master/framework/src/main/resources/config.conf); Nile testnet configuration: [config-nile.conf](https://github.com/tron-nile-testnet/nile-testnet/blob/master/framework/src/main/resources/config-nile.conf)

### Starting a FullNode on the TRON main network

Launch a main-network full node with the built-in default configuration:
```bash
nohup java -jar build/libs/FullNode.jar &
```

* `nohup ... &`: Runs the command in the background and ignores the hangup signal.

> For production deployments or long-running Mainnet nodes, please refer to the below [JVM Parameter Optimization for FullNode](#jvm-parameter-optimization-for-mainnet-fullnode-deployment) guide for the recommended Java commands.

Using the below command, you can monitor the blocks syncing progress:
```bash
tail -f ./logs/tron.log
```

Use [TronScan](https://tronscan.org/#/), TRON's official block explorer, to view main network transactions, blocks, accounts, witness voting, and governance metrics, etc.

Please refer to the subsequent sections for detailed instructions on deploying full nodes within the Nile Testnet and private networks.

#### JVM Parameter Optimization for Mainnet FullNode Deployment

Select the `-Xms` / `-Xmx` heap flags based on your host's physical RAM (set `-Xmx` to ~40% of total RAM on systems with ≥ 32 GB memory):

| Host RAM Profile | `x86_64` (JDK 8 — CMS GC) | `ARM64` (JDK 17 — ZGC) |
| :--- | :--- | :--- |
| **16 GB RAM (Minimum)** | `-Xms9G -Xmx12G` | `-Xmx9G` |
| **32 GB RAM (Recommended)** | `-Xms9G -Xmx13G` | `-Xmx13G` |
| **64 GB RAM (SR Node)** | `-Xms9G -Xmx24G` | `-Xmx24G` |

The complete commands below use the **16 GB minimum** heap settings as a baseline; replace `-Xmx12G` / `-Xmx9G` with `-Xmx13G` on recommended **32 GB** production servers:

##### x86_64 (JDK 8)
```bash
nohup java -Xms9G -Xmx12G -XX:ReservedCodeCacheSize=256m \
    -XX:MetaspaceSize=256m -XX:MaxMetaspaceSize=512m \
    -XX:MaxDirectMemorySize=1G -XX:+PrintGCDetails \
    -XX:+PrintGCDateStamps -Xloggc:gc.log \
    -XX:+UseConcMarkSweepGC -XX:NewRatio=3 \
    -XX:+CMSScavengeBeforeRemark -XX:+ParallelRefProcEnabled \
    -XX:+HeapDumpOnOutOfMemoryError \
    -XX:+UseCMSInitiatingOccupancyOnly -XX:CMSInitiatingOccupancyFraction=70 \
    -jar build/libs/FullNode.jar -c framework/src/main/resources/config.conf &
```
##### arm64 (JDK 17)
```bash
nohup java -Xmx9G -XX:+UseZGC \
    -Xlog:gc,gc+heap:file=gc.log:time,tags,level:filecount=10,filesize=100M \
    -XX:ReservedCodeCacheSize=256m \
    -XX:+UseCodeCacheFlushing \
    -XX:MetaspaceSize=256m -XX:MaxMetaspaceSize=512m \
    -XX:MaxDirectMemorySize=1g \
    -XX:+HeapDumpOnOutOfMemoryError \
    -jar build/libs/FullNode.jar -c framework/src/main/resources/config.conf &
```

##### Java Startup Parameters Explanation
**General & Memory Parameters:**

*   `-Xms` / `-Xmx`: Sets the initial and maximum JVM heap size.
    * For minimum hardware requirements (16 GB RAM servers): Suggested JDK 8 use `-Xms9G -Xmx12G`; JDK 17 use `-Xmx9G`.
    * For servers with ≥32 GB RAM, suggest setting the maximum heap size (`-Xmx`) to 40 % of total RAM, with the minimum to `-Xms9G`.
*   `-XX:MetaspaceSize` / `-XX:MaxMetaspaceSize`: Sets the initial and maximum size of Metaspace (class metadata).
*   `-XX:MaxDirectMemorySize`: Limits the memory used by NIO Direct Byte Buffers.
*   `-XX:ReservedCodeCacheSize`: Sets the maximum size of the JIT code cache.
*   `-XX:+UseCodeCacheFlushing`: Allows the JVM to flush the code cache when full.
*   `-XX:+HeapDumpOnOutOfMemoryError`: Dumps the heap to a file if an OutOfMemoryError occurs.

**JDK 8 (CMS GC) Specific:**

*   `-XX:+UseConcMarkSweepGC`: Enables the Concurrent Mark Sweep (CMS) garbage collector.
*   `-XX:NewRatio=3`: Sets the ratio of Old Generation to Young Generation to 3:1.
*   `-XX:+CMSScavengeBeforeRemark`: Triggers a minor GC before the CMS Remark phase to reduce pause time.
*   `-XX:+ParallelRefProcEnabled`: Enables parallel reference processing to reduce pause times.
*   `-XX:+UseCMSInitiatingOccupancyOnly` & `-XX:CMSInitiatingOccupancyFraction=70`: Forces CMS to start collection when Old Gen is 70% full.
*   `-XX:+PrintGCDetails`, `-XX:+PrintGCDateStamps`, `-Xloggc:gc.log`: Legacy GC logging settings.

**JDK 17 (ZGC) Specific:**

*   `-XX:+UseZGC`: Enables ZGC, a scalable low-latency garbage collector.
*   `-Xlog:gc...`: Unified JVM logging configuration. The example configures GC logs with file rotation (10 files, 100MB each).

### Staring a FullNode on the Nile test network
Utilize the `-c` flag to direct the node to the configuration file corresponding to the desired network. Since Nile TestNet may incorporate features not yet available on the MainNet, it is **strongly advised** to compile the source code following the [Building the Source Code](https://github.com/tron-nile-testnet/nile-testnet/blob/master/README.md#building-the-source-code) instructions for the Nile TestNet.

```bash
nohup java -jar build/libs/FullNode.jar -c framework/src/main/resources/config-nile.conf &
```

Nile resources: explorer, faucet, wallet, developer docs, and network statistics at [nileex.io](https://nileex.io/).

### Access Shasta test network
Shasta does not accept public node peers. Programmatic access is available via TronGrid endpoints; see [TronGrid Service](https://developers.tron.network/docs/trongrid) for details.

Shasta resources: explorer, faucet, wallet, developer docs, and network statistics at [shastaex.io](https://shasta.tronex.io/).

### Starting a FullNode on a private network
To set up a private network for testing or development, follow the [Private Network guidance](https://tronprotocol.github.io/documentation-en/using_javatron/private_network/).

### Starting a SolidityNode
A SolidityNode only synchronizes solidified blocks from a trusted FullNode. The trusted FullNode is configured in the configuration file, with the port number being the gRPC service port of the FullNode.

```
node {
  # trust node for solidity node
  # trustNode = "ip:port"
  trustNode = "127.0.0.1:50051"
  ...
}
```

Starting from version 4.8.1, `SolidityNode.jar` is no longer provided. Instead, SolidityNode is started using the command-line parameter `--solidity`, as shown below:

```
java -Xmx24g -XX:+UseConcMarkSweepGC -jar build/libs/FullNode.jar --solidity -c framework/src/main/resources/config.conf
```
Port Mapping Note: When running with --solidity, solidified HTTP queries bind to node.http.solidityPort (default 8091), while solidified gRPC queries bind to node.rpc.port (default 50051) rather than node.rpc.solidityPort (50061). Adjust -Xmx according to host RAM (e.g., -Xmx13G on 32 GB hosts or -Xmx24G on 64 GB hosts for both x86_64 and ARM64).

### Starting a Lite FullNode

A Lite FullNode boots from a pruned state snapshot (containing full current state + the latest 65,536 blocks) using the standard FullNode.jar without extra CLI flags. Generate a snapshot via java -jar Toolkit.jar db lite -o split -t snapshot -fn <db_path> -ds <export_path> or download an official snapshot into output-directory/database.

Historical query APIs are disabled by default; set node.openHistoryQueryWhenLiteFN = true to query retained blocks. In java-tron v4.8.3+, JSON-RPC queries targeting pruned block heights/receipts return error 4444 Pruned history unavailable.

### Starting an Offline Read-Only Query Node
To serve local HTTP/gRPC queries without P2P network traffic, pass --p2p-disable true at startup and set node.discovery.enable = false, node.active = [], and node.passive = [] in config.conf.

### Starting a Block Production Node

By adding the `--witness` parameter to the FullNode startup command above, the `FullNode` will run as a **Block Production Node** (SR Node). In addition to supporting all FullNode functionalities, a Block Production Node also supports **block production** and **transaction packaging**.

**Important Notes**:

* Ensure that you own a Super Representative (SR) account and have received sufficient votes. If your vote count ranks among the top 27, you need to start an SR Node to participate in block production.
  * Note that even if your node doesn't make it into the top 27, a node started with the `--witness` parameter will still operate as a regular node; once its ranking reaches the top 27, it can immediately begin producing blocks.
* Fill in the **private key** of your Super Representative account in the `localwitness` list of `config.conf`.

Here is an example of the `localwitness` configuration:

```
localwitness = [
    650950B1...295BD812
]
```

For SR nodes running on high-performance servers (e.g., ≥ 64GB RAM), it is strongly recommended to use the following optimized Java startup commands. These configurations are designed to ensure maximum stability and efficiency for block production. Execute the command corresponding to your environment:

#### Option 1: JDK 8 on x86_64
```bash
nohup java -Xms9G -Xmx24G -XX:ReservedCodeCacheSize=256m \
    -XX:MetaspaceSize=256m -XX:MaxMetaspaceSize=512m \
    -XX:MaxDirectMemorySize=1G -XX:+PrintGCDetails \
    -XX:+PrintGCDateStamps  -Xloggc:gc.log \
    -XX:+UseConcMarkSweepGC -XX:NewRatio=3 \
    -XX:+CMSScavengeBeforeRemark -XX:+ParallelRefProcEnabled \
    -XX:+HeapDumpOnOutOfMemoryError \
    -XX:+UseCMSInitiatingOccupancyOnly  -XX:CMSInitiatingOccupancyFraction=70 \
    -jar build/libs/FullNode.jar --witness -c framework/src/main/resources/config.conf &
```

#### Option 2: JDK 17 on arm64
```bash
nohup java -Xms9G -Xmx24G -XX:+UseZGC \
    -Xlog:gc,gc+heap:file=gc.log:time,tags,level:filecount=10,filesize=100M \
    -XX:ReservedCodeCacheSize=256m \
    -XX:+UseCodeCacheFlushing \
    -XX:MetaspaceSize=256m \
    -XX:MaxMetaspaceSize=512m \
    -XX:MaxDirectMemorySize=1g \
    -XX:+HeapDumpOnOutOfMemoryError \
    -jar build/libs/FullNode.jar --witness -c framework/src/main/resources/config.conf &
```

### Master-Slave Mode for Block Production FullNodes

To enhance the reliability of block production FullNodes, you can deploy multiple block production FullNodes for the same account, forming a master-slave mode. When an account with block production rights deploys two or more nodes **(Recommended number: 2)**, it's necessary to configure `node.backup` in each node's configuration file. The descriptions of the `node.backup` configuration items are as follows:

```ini
node.backup {
  # udp listen port, each member should have the same configuration
  port = 10001

  # my priority, each member should use different priority
  priority = 8

  # time interval to send keepAlive message, each member should have the same configuration unit: ms
  keepAliveInterval = 3000

  # peers' IP list, must not include myself
  members = [
    # "ip",
    # "ip"
  ]
}
```
For example, if an account with block production rights deploys two nodes with IPs 192.168.0.100 and 192.168.0.101 respectively, their `node.backup` configurations should be as follows:

- Configuration for IP 192.168.0.100
```ini
node.backup {
  port = 10001
  priority = 8
  keepAliveInterval = 3000
  members = [
    "192.168.0.101"
  ]
}
```

* Configuration for IP 192.168.0.101

```ini
node.backup {
  port = 10001
  priority = 7
  keepAliveInterval = 3000
  members = [
    "192.168.0.100"
  ]
}
```

**Note**:

* A node will only start the backup service when it has synchronized to the latest state. The latest state is defined as: (Node's system time - Latest successfully synchronized block time) < Block production interval (time per slot, currently 3s).
* When a node with high priority fails and loses its master node status, other slave nodes will compete to become the master node. When the high-priority node recovers and meets the conditions for block production again, it will not automatically regain master node status; it needs to wait until the current master node fails before it can compete for the role again.
* Time required for master-slave switchover: When the master node fails, the time it takes for a slave node to switch to a master node is at least 2 * `keepAliveTimeout`, where `keepAliveTimeout` = `keepAliveInterval` * 6.(e.g., 3,000 ms * 6 = 18 seconds by default, resulting in a minimum failover time of ~36 seconds). Two `keepAliveTimeout` periods are needed because the slave node needs to transition through an intermediate "preparatory" state (INIT) to become the master node: Slave -> INIT -> Master.

## Optimizations and Considerations

### Speeding Up Node Data Synchronization

For Mainnet and Nile Testnet, a newly launched node needs to synchronize a large amount of data, which will take a significant amount of time. You can use [data snapshots](https://tronprotocol.github.io/documentation-en/using_javatron/backup_restore/#main-net-data-snapshot) to accelerate node synchronization.

The operational steps are as follows:

1. Download the latest data snapshot.
2. Unzip it to the `output-directory` folder within your `tron` project (default is `output-directory`).
3. Then start the node; the node will continue to synchronize based on the data snapshot.

### Graceful Shutdown & Node Upgrades
Shutdown: Always stop java-tron gracefully with SIGTERM (kill -15 <pid>) so LevelDB/RocksDB buffers flush cleanly. Never use SIGKILL (kill -9), which can corrupt the database and require a full snapshot restore.

Upgrades: Back up config.conf, diff against the new release template, stop with kill -15, replace FullNode.jar and Toolkit.jar, and restart. For active SRs, always drain block production to a standby node before upgrading—never upgrade an active block producer in place.

### Specifying Super Representative Account Private Key Using Keystore + Password

To avoid specifying the private key in plaintext within the configuration file, you can choose to use a `keystore` file and password.

1. **Configuration Steps**:
    * Comment out the `localwitness` configuration item in the node configuration file.
    * Uncomment the `localwitnesskeystore` configuration item and fill in the path to the `keystore` file.
    * Note that the `keystore` file needs to be placed in the current directory where the startup command is executed, or in its subdirectory.
        * For example, if the current directory is `A`, and the `keystore` file path is `A/B/localwitnesskeystore.json`, the configuration should be:

        ```
        localwitnesskeystore = ["B/localwitnesskeystore.json"]
        ```

    * You can use the `registerwallet` command from the `wallet-cli` project to generate the `keystore` file and password, or use the command `java -jar build/libs/FullNode.jar --keystore-factory` to generate them (starting from version 4.8.1, `KeystoreFactory.jar` is no longer provided).

2. **Starting a Block Production Node**:

    * **Starting the node interactively without `nohup` (Recommended)**
        * **Important Notes**: This method requires human interaction to enter the password during node startup. It is recommended to use a session persistence tool, such as `screen` or `tmux`.
  
        ```
        java -Xmx24g -XX:+UseConcMarkSweepGC -jar build/libs/FullNode.jar --witness -c framework/src/main/resources/config.conf
        ```

        * During node startup, the system will prompt you to enter the password. After entering the password correctly, the node will complete its startup.

   Security Warning — Never Pass --password on the Command Line: Passing --password as a CLI argument exposes the plaintext keystore password in process listings (ps aux, /proc/<pid>/cmdline) and shell history. For production SR deployments, start the node inside tmux or screen to enter the password interactively, or use a protected systemd credential/stdin wrapper (Type=simple) without hardcoding secrets in unit files or CLI flags.

### Optimizing Memory Usage with `tcmalloc`

To achieve optimal memory usage, use Google's `tcmalloc` instead of the system's `glibc malloc`.

1. **Install `tcmalloc`**:
    * **Ubuntu 20.04 LTS / Ubuntu 18.04 LTS / Debian stable**:

    ```
    sudo apt install libgoogle-perftools4
    ```

    * **Ubuntu 16.04 LTS**:

    ```
    sudo apt install libgoogle-perftools4
    ```

    * **CentOS 7**:

    ```
    sudo yum install gperftools-libs
    ```

2. **Modify the Startup Script**:

    * Add the following two lines to your node's startup script. Please note that the path to `libtcmalloc.so.4` might vary slightly across different Linux distributions.

    ```
    #!/bin/bash

    export LD_PRELOAD="/usr/lib/libtcmalloc.so.4" # Adjust path according to your system
    export TCMALLOC_RELEASE_RATE=10

    # original start command
    java -jar .....
    ```

    * **Ubuntu 20.04 LTS / Ubuntu 18.04 LTS / Debian stable**:

    ```
    export LD_PRELOAD="/usr/lib/x86_64-linux-gnu/libtcmalloc.so.4"
    export TCMALLOC_RELEASE_RATE=10
    ```

    * **Ubuntu 16.04 LTS**:

    ```
    export LD_PRELOAD="/usr/lib/libtcmalloc.so.4"
    export TCMALLOC_RELEASE_RATE=10
    ```

    * **CentOS 7**:

    ```
    export LD_PRELOAD="/usr/lib64/libtcmalloc.so.4"
    export TCMALLOC_RELEASE_RATE=10
    ```

## Online Node & Peer Management (java-tron v4.8.3+)

Starting in `java-tron v4.8.3 (Antisthenes)`, FullNodes expose an online **Admin JSON-RPC** management interface. Operators can inspect live peer synchronization states, adjust the runtime active peer set, drop stalled connections, and maintain a persistent IP blocklist **without restarting the node**.

Both access transports—local **IPC** and standalone **HTTP**—are **disabled by default** and operate independently of the public JSON-RPC service.

### 1. Enable Local IPC Console (Recommended)

Local IPC is the safest transport for host-level troubleshooting. Running `--attach` starts a lightweight CLI client; it does **not** launch a second `FullNode` process or lock the database.

Merge the following block into your `config.conf`:

```hocon
node.admin.ipc {
  enable = true
  socketDirectory = "" # Leave empty to default to <output-directory>/ipc/<PID>.sock
}

Connect interactively or run a single scripted command (--exec exits with code 0 on success=true and non-zero on any RPC or business failure):

# Interactive console (supports `help` and tab completion)
java -jar build/libs/FullNode.jar --attach output-directory/ipc/<PID>.sock
```

```bash
# One-shot command execution for monitoring scripts
java -jar build/libs/FullNode.jar \
  --attach output-directory/ipc/<PID>.sock \
  --exec "admin_listActivePeers text"
```

**Operational Constraints for IPC:**
* **Path Length & Permissions:** A custom `socketDirectory` must be an existing absolute path on a filesystem supporting POSIX permissions, and the full encoded socket path must not exceed **100 bytes**. Each node instance on the same host must use a separate socket directory.
* **Stale Socket Cleanup:** An ungraceful crash may leave an orphaned `.sock` file inside `output-directory/ipc/` and block subsequent startups. Before deleting any `.sock` file, verify with `pgrep -f FullNode.jar` that no live node process is using it.

### 2. Enable Standalone Admin HTTP (Local Automation Only)

If you need to integrate management commands with local monitoring scripts over HTTP, explicitly add `node.admin.http` to `config.conf` (omitted from the default template to prevent accidental exposure):

```hocon
node.admin.http {
  enable = true
  listenAddress = "127.0.0.1"
  port = 8575
  virtualHosts = ["localhost"]
}
```
Example query (note that Admin HTTP accepts single JSON-RPC requests only; batch arrays are not supported):

Bash
curl -sS [http://127.0.0.1:8575/admin](http://127.0.0.1:8575/admin) \
  -H 'Content-Type: application/json' \
  --data '{"jsonrpc":"2.0","id":1,"method":"admin_listActivePeers","params":[]}'

CRITICAL SECURITY WARNING: The Admin HTTP service has no built-in authentication, and virtualHosts only checks the HTTP Host header (which can be trivially spoofed). Never set listenAddress = "0.0.0.0" on a publicly reachable interface. If remote management is required, enforce access control via SSH port forwarding, private VPC firewall rules, or an authenticating reverse proxy / mTLS. Always inspect both the JSON-RPC error field and business fields (result.success, disconnectedCount) rather than relying on HTTP 200 alone.

### 3. Core Admin Command Reference

#### Peer & Connection Inspection
* **`admin_listActivePeers`** (Read-only)
  * **Description:** Lists all currently connected peers along with connection direction (`active` outbound vs. `passive` inbound), connection duration, average latency, last known block height, synchronization queues (`Sync P/U`, `Req/Remain`, `Proc`), and inactivity duration (`Idle` / `inactiveSeconds`).
  * **Format note:** Pass `"text"` in the local IPC console (`admin_listActivePeers text`) to render a human-readable table; over HTTP JSON-RPC, pass `[]` to receive the structured JSON array.

#### Runtime Active Peer Management
* **`admin_addPeer`** (Runtime only — lost on node restart)
  * **Description:** Adds an endpoint (`IPv4:port` or `[IPv6]:port`) to the runtime active peer set.
  * **Behavior:** A successful return means the endpoint was added to the candidate set; it does **not** guarantee that a TCP handshake has completed immediately, nor does it add the node to the trusted `node.passive` set.
* **`admin_removePeer`** (Runtime only — lost on node restart)
  * **Description:** Removes the specified `IPv4:port` or `[IPv6]:port` endpoint from the runtime active peer set and immediately disconnects its active TCP session.

#### One-Off Connection Disconnect
* **`admin_disconnectPeer`** (Transient)
  * **Description:** Disconnects the current TCP connection for the specified `IPv4:port` or `[IPv6]:port` **without** removing it from the active peer set.
  * **Behavior:** Returning `"changed": false` alongside `"success": true` and `"disconnectedCount": 1` is expected—it confirms the active peer set configuration was intentionally preserved. The peer may reconnect later under normal P2P rules.

#### Persistent Manual IP Blocklist
* **`admin_blockIp`** (Persistent across node restarts)
  * **Description:** Persistently blocks an IPv4 or IPv6 address at the TCP and dialing layers (taking precedence over active peer rules) and drops any existing connections from that IP.
  * **Limitations:** Accepts raw IP addresses only. Does **not** support domain names, CIDR subnets, node IDs, UDP discovery traffic, or automatic TTL expiration. Blocking an already-blocked IP is an idempotent no-op that preserves the original record timestamp.
* **`admin_unblockIp`** (Persistent across node restarts)
  * **Description:** Removes an IPv4 or IPv6 address from the manual blocklist. Subsequent reconnection depends on standard P2P discovery and dialing conditions.
* **`admin_listBlockedIps`** (Read-only)
  * **Description:** Lists all manually blocked IP addresses along with the timestamps when each block record was created.

#### Dynamic Configuration Mode Compatibility
* When `node.dynamicConfig.enable = true` is set in `config.conf`, the active peer list is governed strictly by `node.active` on disk.
* In this mode, `admin_addPeer` and `admin_removePeer` will return a business failure directing you to update the configuration file, whereas `admin_listActivePeers`, `admin_disconnectPeer`, and `admin_blockIp` remain fully operational.

## Default Network Ports & Firewall Policy

The Mainnet `config.conf` ships with the default ports listed below. If you run multiple `java-tron` instances on a single host, override the conflicting port keys in each instance's configuration file.

### P2P Consensus & Block Propagation
* **P2P Sync & Node Discovery**
  * **Configuration Key:** `node.listen.port`
  * **Default Port & Protocol:** `18888` (**TCP & UDP**)
  * **Firewall Policy:** **Public (`0.0.0.0/0`)** — TCP handles block and transaction propagation; UDP handles Kademlia DHT peer discovery. Blocking UDP degrades peer discovery and connectivity.

### HTTP API Endpoints
* **FullNode HTTP API (Latest Chain Head)**
  * **Configuration Key:** `node.http.fullNodePort`
  * **Default Port & Protocol:** `8090` (TCP)
  * **Firewall Policy:** **Internal / Trusted Gateway Only** — Serves unconfirmed head state and transaction broadcasts.
* **Solidity HTTP API (Solidified State)**
  * **Configuration Key:** `node.http.solidityPort`
  * **Default Port & Protocol:** `8091` (TCP)
  * **Firewall Policy:** **Internal / Trusted Gateway Only** — Serves solidified state for deposits and accounting.
* **PBFT HTTP API**
  * **Configuration Key:** `node.http.PBFTPort`
  * **Default Port & Protocol:** `8092` (TCP)
  * **Firewall Policy:** **Internal / Trusted Gateway Only** — Serves PBFT-confirmed state.

### gRPC API Endpoints
* **FullNode gRPC API (Latest Chain Head)**
  * **Configuration Key:** `node.rpc.port`
  * **Default Port & Protocol:** `50051` (TCP)
  * **Firewall Policy:** **Internal / Trusted Gateway Only** — Also used as the `node.trustNode` upstream by SolidityNodes (and serves solidified gRPC queries when running with `--solidity`).
* **Solidity gRPC API (Solidified State)**
  * **Configuration Key:** `node.rpc.solidityPort`
  * **Default Port & Protocol:** `50061` (TCP)
  * **Firewall Policy:** **Internal / Trusted Gateway Only** — Serves solidified gRPC queries on a standard FullNode.
* **PBFT gRPC API**
  * **Configuration Key:** `node.rpc.PBFTPort`
  * **Default Port & Protocol:** `50071` (TCP)
  * **Firewall Policy:** **Internal / Trusted Gateway Only** — Serves PBFT-confirmed gRPC queries.

### JSON-RPC & Online Admin Management
* **Ethereum-Compatible JSON-RPC**
  * **Configuration Key:** `node.jsonrpc.httpFullNodePort`
  * **Default Port & Protocol:** `8545` (TCP)
  * **Firewall Policy:** **Internal / Trusted Gateway Only** — Disabled by default (`node.jsonrpc.httpFullNodeEnable = false`).
* **Admin JSON-RPC HTTP (`java-tron v4.8.3+`)**
  * **Configuration Key:** `node.admin.http.port`
  * **Default Port & Protocol:** `8575` (TCP)
  * **Firewall Policy:** **Loopback (`127.0.0.1`) Only** — Disabled by default; has **zero built-in authentication**. Never expose externally.

### Event Streaming, SR High-Availability & Monitoring
* **ZeroMQ Event Publisher**
  * **Configuration Key:** `event.subscribe.native.bindport`
  * **Default Port & Protocol:** `5555` (TCP)
  * **Firewall Policy:** **Internal Indexer Network Only** — Disabled by default (`event.subscribe.enable = false`).
* **SR Master-Slave Coordination**
  * **Configuration Key:** `node.backup.port`
  * **Default Port & Protocol:** `10001` (**UDP**)
  * **Firewall Policy:** **Strict Private Allowlist (SR Nodes Only)** — Keep-alive packets lack authentication and UDP source IPs can be spoofed; restrict source IPs strictly to paired SR witness nodes.
* **Prometheus Metrics**
  * **Configuration Key:** `node.metrics.prometheus.port`
  * **Default Port & Protocol:** `9527` (TCP)
  * **Firewall Policy:** **Internal Monitoring Network Only** — Disabled by default (`node.metrics.prometheus.enable = false`).

### Production Perimeter Security Rules
1. **Default-Deny Inbound Policy:** On cloud security groups and host firewalls (`ufw`, `iptables`, `nftables`), allow inbound `0.0.0.0/0` **only** on `node.listen.port` (`18888/tcp` and `18888/udp`). Drop all external traffic to HTTP, gRPC, JSON-RPC, Admin, ZeroMQ, Metrics, and SR backup ports.
2. **Gateway Termination for Public RPCs:** If you operate a public RPC service, terminate external traffic at an API gateway or reverse proxy (such as Nginx or Envoy) enforcing **TLS encryption, API key authentication, method allowlisting, and per-IP rate limiting** before forwarding to internal `java-tron` ports.
3. **Isolate SR Master-Slave UDP Traffic:** When running high-availability Super Representative nodes with `node.backup`, bind `10001/udp` over a private VPC or WireGuard tunnel and restrict source IPs strictly to the paired witness nodes.
