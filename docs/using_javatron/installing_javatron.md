# Deploying a java-tron Node

This document guides developers on how to deploy a TRON java-tron node on `Linux` or `macOS` operating systems.

Currently, a java-tron node supports running on both x86_64 and arm64 architectures(support for the arm64 architecture starts from version 4.8.1). JDK support varies by architecture:

- For the x86_64 architecture, currently only JDK 8 (OpenJDK 8u514 recommended) is supported.
- For the arm64 architecture, currently only JDK 17 (OpenJDK 17.0.21.1+2 recommended) is supported.


## Hardware Configuration Requirements

The minimum hardware requirements to run a java-tron node are as follows:

* **CPU**: 8 Cores
* **Memory**: 16 GB
* **SSD**: 3 TB
* **Network Bandwidth**: 100 Mbps

The recommended configuration is:

* **CPU**: 16 Cores
* **Memory**: 32 GB
* **SSD**: 3.5 TB+
* **Network Bandwidth**: 100 Mbps

For a Super Representative (SR) node acting as a **block-production node**, the recommended configuration is:

* **CPU**: 32 Cores
* **Memory**: 64 GB
* **SSD**: 3.5 TB+
* **Network Bandwidth**: 100 Mbps


## Obtaining the java-tron Client

You can directly download the official client [here](https://github.com/tronprotocol/java-tron/releases), or you can compile the source code yourself to package the client.

### Prerequisites for Compiling java-tron

Before compiling java-tron, make sure you have:

- Operating system: `Linux` or `macOS` (`Windows` is not supported).
- Git and the correct JDK version installed based on your CPU architecture.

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

    - Install Java SE 8 (JDK 8, OpenJDK 8u514 recommended).
    - Verify:

    ```bash
    java -version
    ```

    The output should show a version starting with `1.8`.

- If your architecture is `arm64` or `aarch64` (Apple Silicon / ARM servers):

    - Install Java SE 17 (JDK 17, OpenJDK 17.0.21.1+2 recommended).
    - Verify:

    ```bash
    java -version
    ```

    The output should show a version starting with `17`.

### Compiling java-tron Source Code

1. Clone the repo and switch to the `master` branch:

    ```bash
    git clone https://github.com/tronprotocol/java-tron.git
    cd java-tron
    git checkout -t origin/master
    ```

2. Then, run the following commands to build java-tron:

    ```bash
    ./gradlew clean build -x test
    ```

    * The `-x test` parameter skips the execution of test cases. You can remove this parameter to execute test during compilation, but this will increase the compilation time.
    * If the build fails with `DependencyVerificationException`, retry once with `--refresh-dependencies`:

        ```bash
        ./gradlew clean build -x test --refresh-dependencies
        ```

        The `--refresh-dependencies` option refreshes dependencies; it does not regenerate `gradle/verification-metadata.xml`. If verification still fails, do not regenerate the metadata merely to bypass the check. Confirm that the source checkout is unmodified, and contact the java-tron maintainers if you need further assistance.

    * After compilation is complete, the `FullNode.jar` file will be generated in the `java-tron/build/libs/` directory.

## Starting a java-tron Full Node { #starting-a-java-tron-node }

A full node acts as a gateway to the TRON network, exposing comprehensive interfaces via HTTP and RPC APIs. Through these endpoints, clients may execute asset transfers, deploy smart contracts, and invoke on-chain logic. It must join a TRON network to participate in the network's consensus and transaction processing.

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

### Using the startup scripts

#### Starting and stopping a node with `start.sh`

Check the [JDK requirements](#prerequisites-for-compiling-java-tron) and place [`start.sh`](https://github.com/tronprotocol/java-tron/blob/master/start.sh), `FullNode.jar`, and `config.conf` in the same directory. Run the following command from that directory to start the node. If the script identifies a matching process in the node directory, it restarts the node. If you started the node manually, stop it first to avoid launching a second instance.

```bash
bash start.sh --run
```

To stop the node, run `bash start.sh --stop` from the same directory.

To download and start a Mainnet node, run `bash start.sh --release --run`. The script downloads the Mainnet configuration and the JAR for your architecture into `FullNode/` and verifies the JAR's GPG signature before starting the node. See the [startup script guide](https://github.com/tronprotocol/java-tron/blob/master/shell.md) for prerequisites and options.

#### Starting a Mainnet node with Docker

Check the [Docker prerequisites](https://github.com/tronprotocol/java-tron/blob/master/docker/docker.md#prerequisites), then run the following commands from the root of the java-tron repository.

```bash
bash docker/docker.sh --pull
bash docker/docker.sh --run
```

By default, the script binds HTTP (`8090`) and gRPC (`50051`) to `127.0.0.1` on the host and publishes P2P port `18888` over TCP and UDP on all host interfaces. See the [Docker guide](https://github.com/tronprotocol/java-tron/blob/master/docker/docker.md) for configuration options.

### Optimizing Memory Usage with `tcmalloc`

Before starting a java-tron node with `java -jar` on Linux, please configure the `tcmalloc` allocator provided by [gperftools](https://github.com/gperftools/gperftools) to help control memory usage while the node is running.

!!! note
    This optimization applies only to Linux. No `tcmalloc` configuration is required when running java-tron directly on macOS.

    The official java-tron Docker images for version 4.8.1 and later already include `tcmalloc`; no manual configuration is required.

1. **Install the gperftools runtime library**:

    * **Ubuntu 22.04**:

        ```bash
        sudo apt update
        sudo apt install libgoogle-perftools4
        ```

    * **Ubuntu 24.04 / Ubuntu 26.04 / Debian 13**:

        ```bash
        sudo apt update
        sudo apt install libgoogle-perftools4t64
        ```

    For other supported Linux distributions, install the package that provides `libtcmalloc.so.4` using the distribution's package manager.

2. **Locate and preload the library**:

    The library path depends on the distribution and CPU architecture. For example, Debian-based x86_64 systems commonly install it under `/usr/lib/x86_64-linux-gnu/`, while ARM64 systems use `/usr/lib/aarch64-linux-gnu/`. Resolve the installed path instead of copying an architecture-specific path:

    ```bash
    TCMALLOC_PATH="$(ldconfig -p | awk '$1 == "libtcmalloc.so.4" {print $NF; exit}')"

    if [ -z "$TCMALLOC_PATH" ]; then
        echo "libtcmalloc.so.4 was not found" >&2
        exit 1
    fi

    export LD_PRELOAD="$TCMALLOC_PATH"
    export TCMALLOC_RELEASE_RATE=10
    ```

    Run the appropriate `java -jar` startup command from the following sections in the same shell, or add these lines before the Java command in your node's startup script.

3. **Verify that `tcmalloc` is loaded**:

    After starting the FullNode, check the process memory map:

    ```bash
    FULLNODE_PID="$(pgrep -f 'FullNode.jar' | head -n 1)"
    grep tcmalloc "/proc/$FULLNODE_PID/maps"
    ```

    If `tcmalloc` is active, the command prints the path of the loaded `libtcmalloc` library.

### Starting a FullNode on the TRON main network

If the current working directory does not contain `./config.conf`, the following command starts a Mainnet FullNode with the `config.conf` bundled in the JAR. If `./config.conf` exists, java-tron loads that file first. Use `-c` with an explicit path to avoid ambiguity; see [Node Configuration](configuration.md#configuration-files-and-precedence) for the complete resolution order.

```bash
nohup java -jar build/libs/FullNode.jar &
```

* `nohup ... &`: Runs the command in the background and ignores the hangup signal.

> For production deployments or long-running Mainnet nodes, please refer to the below [JVM Parameter Optimization for FullNode](#jvm-parameter-optimization-for-mainnet-fullnode-deployment) guide for the recommended Java commands.

Using the command below, you can monitor the block synchronization progress:

```bash
tail -F ./logs/tron.log
```

Use [TronScan](https://tronscan.org/#/), TRON's official block explorer, to view main network transactions, blocks, accounts, witness voting, and governance metrics, and more.

Please refer to the subsequent sections for detailed instructions on deploying full nodes within the Nile Testnet and private networks.

#### JVM Parameter Optimization for Mainnet FullNode Deployment

For higher efficiency and stability when connecting to Mainnet, please refer to the following full Java startup parameters for different architectures:

##### x86_64 (JDK 8)

```bash
nohup java -Xms9G -Xmx12G -XX:ReservedCodeCacheSize=256m \
    -XX:MetaspaceSize=256m -XX:MaxMetaspaceSize=512m \
    -XX:MaxDirectMemorySize=1G -XX:+PrintGCDetails \
    -XX:+PrintGCDateStamps  -Xloggc:gc.log \
    -XX:+UseConcMarkSweepGC -XX:NewRatio=3 \
    -XX:+CMSScavengeBeforeRemark -XX:+ParallelRefProcEnabled \
    -XX:+HeapDumpOnOutOfMemoryError \
    -XX:+UseCMSInitiatingOccupancyOnly  -XX:CMSInitiatingOccupancyFraction=70 \
    -jar build/libs/FullNode.jar -c framework/src/main/resources/config.conf &
```

##### arm64 (JDK 17)

```bash
nohup java -Xmx9G -XX:+UseZGC \
    -Xlog:gc,gc+heap:file=gc.log:time,tags,level:filecount=10,filesize=100M \
    -XX:ReservedCodeCacheSize=256m \
    -XX:+UseCodeCacheFlushing \
    -XX:MetaspaceSize=256m \
    -XX:MaxMetaspaceSize=512m \
    -XX:MaxDirectMemorySize=1g \
    -XX:+HeapDumpOnOutOfMemoryError \
    -jar build/libs/FullNode.jar -c framework/src/main/resources/config.conf &
```

##### Java Startup Parameters Explanation

**General & Memory Parameters:**

*   `-Xms` / `-Xmx`: Sets the initial and maximum JVM heap size.
    * For minimum hardware requirements (16 GB RAM servers): Suggested JDK 8 use `-Xms9G -Xmx12G`; JDK 17 use `-Xmx9G`.
    * For servers with ≥32 GB RAM, suggest setting the maximum heap size (`-Xmx`) to 40 % of total RAM, with the minimum to `-Xms9G`.
*   `-XX:MetaspaceSize`: Sets the initial class metadata usage threshold that triggers garbage collection.
*   `-XX:MaxMetaspaceSize`: Sets the maximum size of Metaspace used to store class metadata.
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

### Starting a FullNode on the Nile test network

Utilize the `-c` flag to direct the node to the configuration file corresponding to the desired network. Since Nile TestNet may incorporate features not yet available on the MainNet, it is **strongly advised** to compile the source code following the [Building the Source Code](https://github.com/tron-nile-testnet/nile-testnet/blob/master/README.md#building-the-source-code) instructions for the Nile TestNet.

```bash
nohup java -jar build/libs/FullNode.jar -c framework/src/main/resources/config-nile.conf &
```

Nile resources: explorer, faucet, wallet, developer docs, and network statistics at [nileex.io](https://nileex.io/).

### Access Shasta test network

Shasta does not accept public node peers. Programmatic access is available via TronGrid endpoints; see [TronGrid Service](https://developers.tron.network/docs/trongrid) for details.

Shasta resources: explorer, faucet, wallet, developer docs, and network statistics at [shasta.tronex.io](https://shasta.tronex.io/).

### Starting a FullNode on a private network

To set up a private network for testing or development, follow the [Private Network guidance](private_network.md).

### Starting a SolidityNode

A SolidityNode only synchronizes solidified blocks from a trusted FullNode. The trusted FullNode is configured in the configuration file, with the port number being the gRPC service port of the FullNode.

```properties
node {
  # trust node for solidity node
  # trustNode = "ip:port"
  trustNode = "127.0.0.1:50051"
  ...
}
```

Starting from version 4.8.1, `SolidityNode.jar` is no longer provided. Instead, start SolidityNode by passing `--solidity` to `FullNode.jar`. Use the command that matches the architecture and required JDK described at the beginning of this page.

#### x86_64 (JDK 8)

```bash
java -Xmx24G -XX:+UseConcMarkSweepGC \
    -jar build/libs/FullNode.jar --solidity \
    -c framework/src/main/resources/config.conf
```

#### arm64 (JDK 17)

```bash
java -Xmx9G -XX:+UseZGC \
    -Xlog:gc,gc+heap:file=gc.log:time,tags,level:filecount=10,filesize=100M \
    -jar build/libs/FullNode.jar --solidity \
    -c framework/src/main/resources/config.conf
```

`-XX:+UseConcMarkSweepGC` is a JDK 8 option and is not available on JDK 17.

#### Configuring Conditional Shutdown

SolidityNode supports the same `node.shutdown` conditions as FullNode. After persisting the target block, the node shuts down when it receives the next block. On a FullNode, transaction broadcasts may return `SERVER_BUSY` shortly before shutdown.

Configure exactly one of `BlockTime`, `BlockHeight`, or `BlockCount`. For example:

```properties
node.shutdown = {
  # Next 08:59:54 UTC after the head block's timestamp at startup
  BlockTime = "54 59 08 * * ?"

  # Alternatively, configure exactly one of the following:
  # BlockHeight = 33350800
  # BlockCount = 12
}
```

| Parameter | Description |
|---|---|
| `BlockTime` | A Quartz cron expression in UTC. At startup, the node finds the first scheduled time after the head block's timestamp. It targets the first block whose timestamp is at or after that time. |
| `BlockHeight` | The target persisted block height at which the node shuts down. Use a positive value that is not lower than the node's current head height. A negative value is treated as unset. A positive value below the current head causes startup to fail. A value of `0` is accepted but normally does not establish an active shutdown target; if the current head is also `0` and `--p2p-disable` is not enabled, the node exits immediately. Do not use `0` as a shutdown height. |
| `BlockCount` | The number of additional blocks to synchronize after startup before shutting down. Use a value greater than `0`. A value of `0` causes startup to fail, while a negative value is treated as unset. |

If more than one shutdown condition is enabled, or `BlockTime` is invalid, parameter initialization fails and the node does not start.


### Starting a Block Production Node

By adding the `--witness` parameter to the FullNode startup command above, the `FullNode` will run as a **Block Production Node** (SR Node). In addition to supporting all FullNode functionalities, a Block Production Node also supports **block production** and **transaction packaging**.

**Important Notes**:

* Ensure that you own a Super Representative (SR) account and have received sufficient votes. If your vote count ranks among the top 27, you need to start an SR Node to participate in block production.
    * A node started with the `--witness` parameter continues to operate as a regular FullNode if its account has not yet been elected as one of the top 27 SRs. Once the account is selected among the top 27 SRs during maintenance, the node can begin producing blocks in its scheduled slots starting with the upcoming epoch.
* For production, store the SR's authorized block-signing key in [an encrypted keystore](#specifying-super-representative-account-private-key-using-keystore-password) and enter the password at startup.

Supplying a plaintext private key through `localwitness` or `-p` (`--private-key`) is deprecated. In witness mode (`-w` or `--witness`), the node logs a warning at startup if you use either method.

Startup fails if the supplied key is not a valid 32-byte secp256k1 private key. The following example shows the legacy `localwitness` format with an abbreviated key.

```properties
localwitness = [
    650950B1...295BD812
]
```

!!! warning "Protect the SR private key"
    The `localwitness` list stores the SR account private key in plaintext. Anyone who can read the file can take over block production for your SR, so protect it:

    - Restrict file permissions so only the node's owner can read the configuration: `chmod 600 config.conf` (apply the same to the keystore file if you use one).
    - Never commit a configuration file containing a real private key to Git — it remains in history even after the file is deleted. Keep key-bearing files outside the repository and add them to `.gitignore`.

For SR nodes running on high-performance servers (e.g., ≥ 64GB RAM), it is strongly recommended to use the following optimized Java startup commands. These configurations are designed to ensure maximum stability and efficiency for block production. Choose the command for your platform.

If you use an encrypted keystore, start a `tmux` or `screen` session, run the command in the foreground, and enter the password when prompted.

#### Option 1: JDK 8 on x86_64

```bash
java -Xms9G -Xmx24G -XX:ReservedCodeCacheSize=256m \
    -XX:MetaspaceSize=256m -XX:MaxMetaspaceSize=512m \
    -XX:MaxDirectMemorySize=1G -XX:+PrintGCDetails \
    -XX:+PrintGCDateStamps  -Xloggc:gc.log \
    -XX:+UseConcMarkSweepGC -XX:NewRatio=3 \
    -XX:+CMSScavengeBeforeRemark -XX:+ParallelRefProcEnabled \
    -XX:+HeapDumpOnOutOfMemoryError \
    -XX:+UseCMSInitiatingOccupancyOnly  -XX:CMSInitiatingOccupancyFraction=70 \
    -jar build/libs/FullNode.jar --witness -c framework/src/main/resources/config.conf
```

#### Option 2: JDK 17 on arm64

```bash
java -Xms9G -Xmx24G -XX:+UseZGC \
    -Xlog:gc,gc+heap:file=gc.log:time,tags,level:filecount=10,filesize=100M \
    -XX:ReservedCodeCacheSize=256m \
    -XX:+UseCodeCacheFlushing \
    -XX:MetaspaceSize=256m \
    -XX:MaxMetaspaceSize=512m \
    -XX:MaxDirectMemorySize=1g \
    -XX:+HeapDumpOnOutOfMemoryError \
    -jar build/libs/FullNode.jar --witness -c framework/src/main/resources/config.conf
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

  # peers' IP address or domain name list, must not include myself
  members = [
    # "ip-or-domain",
    # "ip-or-domain"
  ]
}
```

Each `members` entry can be a domain name, an IPv4 address, or an IPv6 literal. Do not include a port in a member entry; all members use the UDP port configured separately by `node.backup.port`. Unlike IPv6 addresses in peer connection lists, IPv6 literals in `node.backup.members` are written without brackets and must not contain leading or trailing whitespace.

At startup, java-tron validates backup members one by one and resolves domain names to IP addresses. If any member cannot be resolved, parameter initialization fails and the node does not start. After startup, domain names in `members` are resolved again every 60 seconds so that DNS address changes can take effect. If a refresh fails, java-tron continues using the previously resolved IP address.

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
* Time required for master-slave switchover: When the master node fails, the time it takes for a slave node to switch to a master node is at least 2 * `keepAliveTimeout`, where `keepAliveTimeout` = `keepAliveInterval` * 6. Two `keepAliveTimeout` periods are needed because the slave node needs to transition through an intermediate "preparatory" state (INIT) to become the master node: Slave -> INIT -> Master.

!!! warning "Restrict access to the master-slave communication UDP port"
    If you deploy a master node and a slave node, verify that firewall rules on **both nodes** restrict the master-slave communication UDP port (`node.backup.port`, **10001** by default, or your configured port), which is used for keep-alive messages, so that only these two nodes can communicate through it.

    Keep-alive messages lack authentication, and UDP source IP addresses can be spoofed. Keep this port inaccessible from the public internet to reduce the risk of forged keep-alive messages disrupting block production.

## Optimizations and Considerations

### Speeding Up Node Data Synchronization

For Mainnet and Nile Testnet, a newly launched node needs to synchronize a large amount of data, which will take a significant amount of time. You can use [data snapshots](backup_restore.md#mainnet-data-snapshots) to accelerate node synchronization.

The operational steps are as follows:

1. Download the latest data snapshot.
2. Unzip it to the `output-directory` folder within your `tron` project (default is `output-directory`).
3. Then start the node; the node will continue to synchronize based on the data snapshot.

### Specifying Super Representative Account Private Key Using Keystore + Password

To avoid specifying the private key in plaintext within the configuration file, you can choose to use a `keystore` file and password.

1. **Configuration Steps**:
    * Comment out the `localwitness` configuration item in the node configuration file.
    * Uncomment the `localwitnesskeystore` configuration item and fill in the path to the `keystore` file.
    * Note that the `keystore` file needs to be placed in the current directory where the startup command is executed, or in its subdirectory.
        * For example, if the current directory is `A`, and the `keystore` file path is `A/B/localwitnesskeystore.json`, the configuration should be:

        ```properties
        localwitnesskeystore = ["B/localwitnesskeystore.json"]
        ```

    * For an existing SR, the keystore must encrypt the private key corresponding to the address that is currently authorized on-chain to produce blocks. By default, this is the SR account address. If block-production authority has been assigned through the SR's witness permission to a different address, use the private key corresponding to that authorized address. Use Toolkit's [`keystore import`](toolkit.md#import-a-private-key) to create the encrypted keystore from the existing key:

        ```bash
        # Encrypt the currently authorized block-signing private key in a keystore
        java -jar build/libs/Toolkit.jar keystore import
        ```

        If the authorized block-signing address differs from the SR account address, also set `localWitnessAccountAddress` to the SR account's Base58Check address:

        ```properties
        localWitnessAccountAddress = "SR_ACCOUNT_BASE58CHECK_ADDRESS"
        localwitnesskeystore = ["B/localwitnesskeystore.json"]
        ```

        Replace the address placeholder with the SR account address, and adjust the keystore path to the file containing the authorized signing key. If `localWitnessAccountAddress` is omitted, java-tron uses the address derived from the signing key as the witness account address. When this address differs from the SR account address, the node cannot produce blocks for that SR.

        Do not use `keystore new` merely to migrate an existing SR: it generates a random key that cannot produce blocks for that SR unless its derived address is first authorized as the SR's witness permission. For a new SR identity, or as part of a planned witness-permission rotation, you may generate a new key with [`keystore new`](toolkit.md#generate-a-keystore) or the `registerwallet` command from `wallet-cli`, then complete the required on-chain registration or permission update before starting block production.

        Use the Toolkit commands above for keystore management. FullNode does not support `--keystore-factory`, and the standalone `KeystoreFactory.jar` is no longer distributed.

2. **Starting a Block Production Node**:

    * **Interactive Startup without `nohup` (Recommended)**
        * **Notes**: This method requires manually entering the password during node startup. It is highly recommended to run this inside a session persistence tool such as `screen` or `tmux`.

        On x86_64 with JDK 8:

        ```bash
        java -Xmx24G -XX:+UseConcMarkSweepGC \
            -jar build/libs/FullNode.jar --witness \
            -c framework/src/main/resources/config.conf
        ```

        On arm64 with JDK 17:

        ```bash
        java -Xmx24G -XX:+UseZGC \
            -Xlog:gc,gc+heap:file=gc.log:time,tags,level:filecount=10,filesize=100M \
            -jar build/libs/FullNode.jar --witness \
            -c framework/src/main/resources/config.conf
        ```

        * During node startup, the system will prompt you to enter the password. After entering the password correctly, the node will complete its startup.

    * **Using `nohup` to pass the password directly in the command line via `--password`**

        On x86_64 with JDK 8:

        ```bash
        nohup java -Xmx24G -XX:+UseConcMarkSweepGC \
            -jar build/libs/FullNode.jar --witness \
            -c framework/src/main/resources/config.conf \
            --password "your_password" > start.log 2>&1 &
        ```

        On arm64 with JDK 17:

        ```bash
        nohup java -Xmx24G -XX:+UseZGC \
            -Xlog:gc,gc+heap:file=gc.log:time,tags,level:filecount=10,filesize=100M \
            -jar build/libs/FullNode.jar --witness \
            -c framework/src/main/resources/config.conf \
            --password "your_password" > start.log 2>&1 &
        ```
