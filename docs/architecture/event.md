# Event Subscription

TRON provides a robust event subscription mechanism that allows developers to capture critical on-chain events in real-time. This includes transaction statuses, contract invocations, and block production, facilitating the development of feature-rich decentralized applications (dApps).

TRON offers two primary event subscription methods, allowing developers to choose based on their specific use cases:

* [Local Event Plugin Subscription](#local-event-plugin-subscription-recommended)
* [Built-in Message Queue (ZeroMQ) Subscription](#built-in-message-queue-subscription-zeromq)

## Local Event Plugin Subscription (Recommended)

This method utilizes an extensible plugin architecture to persistently store on-chain events in external systems, such as **MongoDB** or **Kafka**, either in real-time or in batches. Designed specifically for production environments, this solution caters to applications requiring high reliability, durable storage, and robust data analysis capabilities.

This method has the following advantages:

- **Diverse Plugin Support:** Currently supports Kafka and MongoDB.
- **Rich Data Types**: Enables subscriptions to blocks, transactions, smart contract events, and logs.
- **Advanced Filtering**: Supports filtering of events based on user-defined criteria.
- **Historical Event Replay**: The V2.0 framework allows syncing historical events from any specified block height.
- **Production-Grade Reliability**: Ideal for applications requiring high data integrity and dependability.

!!! note "Version compatibility"

    Starting from java-tron v4.8.2, event plugins must declare `Plugin-Version` **3.0.0 or later**. Older event-plugin builds, such as 2.2.0, are rejected during node startup because they depend on libraries that are no longer bundled with java-tron. If an incompatible plugin is configured, the node fails event subscription initialization instead of silently dropping triggers.


### Event Service Framework

java-tron currently supports two versions of the event service framework: `V1.0` and `V2.0`.

- **V1.0**: Only supports real-time event streaming for newly produced blocks.
- **V2.0 (Recommended)**:  Introduces a historical event replay feature, enabling synchronization from a specified block height.

For a detailed comparison and guidance, refer to: [Introduction to Event Service Framework V2.0](https://medium.com/tronnetwork/event-service-framework-v2-0-0622f2f07249).

**Workflow of Event Service**:

1. **Event Capture**: The TRON node extracts event data from on-chain blocks.
2. **Event Queuing**: Events are encapsulated and added to a buffer queue.
3. **Plugin Consumption**: The event plugin asynchronously consumes events from the queue.
4. **Event Delivery**: The plugin pushes the processed data to the target system (e.g., Kafka or MongoDB).
5. **Application Logic**: Downstream applications continuously process the event data.

#### How to Migrate to Event Service Framework V2.0 

The `V2.0` event service framework introduces a historical event replay feature and includes comprehensive optimizations to the event push mechanism. This guide outlines the procedure for migrating to `V2.0`.

**Pre-Migration Considerations**

Before migrating, please consider the following factors:

- Internal Transaction Log Support: `V2.0` currently does not support internal transaction logs (the `internalTransactionList` field is `null`, not an empty array). If your application has a dependency on this field, you must remain on `V1.0`.
- Plugin Version: Use event-plugin `3.0.0` or later. java-tron v4.8.2 rejects older plugin packages during startup.
 
**Migration Procedure**

##### Step 1: Obtain the New Event Plugin

You can get the source code from GitHub and build it yourself, or download the officially released version directly.

* Build from Source:

```bash
git clone git@github.com:tronprotocol/event-plugin.git
cd event-plugin
git checkout master
./gradlew build
```

After the build is complete, the generated `.zip` file is the plugin package.


* Download the Official Release:

Visit the [event-plugin Releases page](https://github.com/tronprotocol/event-plugin/releases) to download the latest plugin package.

##### Step 2: Modify the FullNode Configuration

In your `config.conf` file, set the event service version to `V2.0` by setting the value to 1.

```properties
event.subscribe.enable = true
event.subscribe.version = 1 # 1 for V2.0, 0 for V1.0
```

##### Step 3: Configure the Event Plugin

The configuration process for the new plugin is mostly identical to the old version. You can refer to the official documentation for deployment:

- [Deploying the Event Plugin (MongoDB)](#mongodb-plugin-deployment-and-usage)
- [Deploying the Event Plugin (Kafka)](#kafka-plugin-deployment-and-usage)

##### Step 4 (Optional): Configure the Starting Point for Historical Sync

If you need to sync historical events starting from a specific block height, add the following setting to your configuration file.

```properties
event.subscribe.startSyncBlockNum = <block_height>
```

##### Step 5: Start the Fullnode and Plugin

After completing the configuration, start the `FullNode` normally. `event.subscribe.enable = true` enables event subscription from the configuration file.

```bash
java -jar build/libs/FullNode.jar -c framework/src/main/resources/config.conf
```

### Kafka Plugin: Deployment and Usage

This guide is designed to help developers efficiently use the Kafka event subscription plugin to listen for on-chain events on the TRON network. We will walk you through the entire process step-by-step, from environment setup to deployment, configuration, and final verification.

The main steps include:

- [Checking System Configuration](#recommended-system-configuration)
- [Compiling the Event Plugin](#compiling-the-kafka-event-plugin)
- [Deploying and Running Kafka](#deploying-and-running-kafka)
- [Configuring Event Subscription Rules](#configuring-event-subscription)
- [Creating the Kafka Subscription Topic](#creating-a-kafka-subscription-topic)
- [Starting the Event Subscription Node](#starting-the-event-subscription-node)


#### Recommended System Configuration

To ensure the stable operation of your TRON node and event subscription service, the following system configuration is recommended:

* **CPU**: 16 cores or higher
* **RAM**: 32 GB or higher
* **SSD**: 2.5 TB or more of storage space
* **Operating System**: Linux or macOS


#### Compiling the Kafka Event Plugin

First, you need to clone the `event-plugin` project from its GitHub repository and compile it to generate the plugin's `.zip` file. Please follow these steps:

```bash
git clone https://github.com/tronprotocol/event-plugin.git
cd event-plugin
./gradlew build
```

After a successful compilation, you will find the generated `.zip` plugin file in the `event-plugin/build/plugins/` directory, for example, `plugin-kafka-*.zip`. For java-tron v4.8.2 and later, choose a package whose `Plugin-Version` is `3.0.0` or later.



#### Deploying and Running Kafka

##### Step 1. Installing Kafka

In a Linux environment, please follow these steps to install Kafka:

```bash
cd /usr/local
wget https://archive.apache.org/dist/kafka/2.8.0/kafka_2.13-2.8.0.tgz
tar -xzf kafka_2.13-2.8.0.tgz
```

##### Step 2: Running Kafka

In a Linux environment, please follow these steps to start the ZooKeeper and Kafka Broker services:

```shell
cd /usr/local/kafka_2.13-2.8.0
# Start the ZooKeeper service
bin/zookeeper-server-start.sh config/zookeeper.properties &
# Start the Kafka Broker service
bin/kafka-server-start.sh config/server.properties &
```


#### Configuring Event Subscription

To support Kafka event subscriptions, you need to modify the Fullnode's configuration file (`config.conf`) by adding the `event.subscribe` section.


```properties
event.subscribe = {
  enable = true
  version = 1 
  startSyncBlockNum = 0 

  native = {
    useNativeQueue = false 
  }

  path = "" 
  server = "" 
  dbconfig = "" 
  contractParse = true
  topics = []
  filter = {}
}
```

**Field Descriptions**:

* `version`: The version of the event service framework. `1` indicates V2.0, while `0` indicates V1.0. If not configured, it defaults to V1.0.
* `enable`: The global event subscription switch. If `false`, event subscription is disabled and the plugin path, topics, and filter settings are not applied, unless the legacy `--es` command-line flag is also specified.
* `startSyncBlockNum`: A new feature in v2.0 designed for historical data subscriptions. It allows the service to start processing and pushing events from a specific historical block height stored on the local node.
    * If `startSyncBlockNum <= 0`, this feature is disabled.
    * If `startSyncBlockNum > 0`, this feature is enabled, and historical event synchronization will begin from the specified block height. **Note**: We recommend using the latest version of the event plugin when enabling this feature.
* `native.useNativeQueue`: Specifies whether to use the built-in message queue (ZeroMQ) for event subscriptions. If you need to support Kafka event subscriptions, ensure this field is set to `false`; otherwise, Kafka subscriptions will not work.
* `path`: The absolute local path to the plugin ZIP file you built or downloaded, e.g., `plugin-kafka-3.0.0.zip`. For java-tron v4.8.2 and later, the plugin package must declare `Plugin-Version` `3.0.0` or later. Please ensure the path is correct, or the plugin will fail to load.
* `server`: The Kafka server address in `ip:port` format. The default Kafka port is `9092`. Please ensure the port number is correct and that the Kafka service is accessible.
* `dbconfig`: This option is only for the MongoDB plugin and should be ignored for the Kafka plugin.
* `contractParse`: Controls whether contract logs are ABI-decoded. When `true` (the default), logs that match a non-anonymous event definition in the contract's ABI are classified as decoded `contractevent` triggers, while unmatched logs are classified as raw `contractlog` triggers. When `false`, ABI decoding is skipped and all logs are classified as raw `contractlog` triggers. The same rules apply to `solidityevent` and `soliditylog`. Delivery requires the corresponding subscription to be enabled.
* `topics`: Configure the events to subscribe to. For more details, please refer to the [Event Types](#event-types) section below.
* `filter`: Filtering parameters. For more details, please refer to the [Event Filtering](#event-filtering) section below.

#### Event Types

TRON event subscription supports 7 types of events: `block`, `transaction`, `contractevent`, `contractlog`, `solidity`, `solidityevent`, and `soliditylog`. Developers should configure these based on their application's specific needs. **We recommend subscribing to only 1-2 event types. Enabling too many triggers can lead to performance degradation.**

On a chain reorganization, the node re-emits rolled-back real-time `block`, `transaction`, `contractevent`, and `contractlog` triggers with `removed=true`. Events from the replacement fork branch are then emitted normally with `removed=false`. Downstream consumers should treat a trigger with `removed=true` as a rollback signal and undo or mark the previously consumed event for the same block / transaction / log. Solidified triggers (`solidified=true`, `solidityevent`, and `soliditylog`) only represent solidified data; rollback contract triggers are not cached into the solidity event/log queues.

##### 1. Transaction Event

Subscribes to events related to on-chain transactions.

Configuration Example:

```properties
event.subscribe.topics = [
  {
    triggerName = "transaction"
    enable = false
    topic = "transaction"
    solidified = false
    ethCompatible = false
  }
]
```

Parameters:

- `triggerName`: (String) The event type identifier. For transaction events, this value is fixed to `transaction`.
- `enable`: (Boolean) Enables or disables the subscription for this event type.
- `topic`: (String) The Kafka topic name or MongoDB collection name for receiving this event type. This value must match the configuration in MongoDB or Kafka.
- `solidified`: (Boolean) If set to `true`, the subscription will only deliver events for transactions included in solidified blocks.
- `ethCompatible`: (Boolean) If set to `true`, the event payload will include Ethereum-compatible fields (e.g., `transactionIndex`, `logList`).

Key Fields in Transaction Events:

- `transactionId`: The transaction hash.
- `blockNumber`: The block height containing the transaction.
- `energyUsageTotal`: The total amount of Energy consumed by the transaction.
- `energyFee`: The amount of TRX burned to pay for Energy, in sun.
- `energyUnitPrice`: The price per unit of Energy at the block timestamp, in sun. Populated only when `ethCompatible = true` and transaction results are available for every transaction in the block. Defaults to `0`.
- `removed`: `true` if this transaction event is being rolled back because of a chain reorganization; otherwise `false`.


For a complete list of fields, see the [TransactionLogTrigger](https://github.com/tronprotocol/java-tron/blob/develop/common/src/main/java/org/tron/common/logsfilter/trigger/TransactionLogTrigger.java) source code.

##### 2. Block Events

Subscribes to events triggered upon the creation of new blocks.

Configuration Example:

```properties
event.subscribe.topics = [
  {
    triggerName = "block"
    enable = false
    topic = "block"
    solidified = false
  }
]
```

Key Fields in Block Events:

- `blockHash`: The hash of the block.
- `blockNumber`: The block height.
- `transactionSize`: The total number of transactions included in the block.
- `latestSolidifiedBlockNumber`: The block number of the most recently solidified block at the time of this event.
- `transactionList`: An array of transaction hashes contained within the block.
- `removed`: `true` if this block event is being rolled back because of a chain reorganization; otherwise `false`.


For a complete list of fields, see the [BlockLogTrigger](https://github.com/tronprotocol/java-tron/blob/develop/common/src/main/java/org/tron/common/logsfilter/trigger/BlockLogTrigger.java) source code.

##### 3. Contract Events and Logs

Subscribes to smart contract events and logs generated during contract execution.

Configuration Example:

```properties
event.subscribe.topics = [
  {
    triggerName = "contractevent"
    enable = false
    topic = "contractevent"
  },
  {
    triggerName = "contractlog"
    enable = false
    topic = "contractlog"
  },
  {
    triggerName = "solidityevent"
    enable = false
    topic = "solidityevent"
  },
  {
    triggerName = "soliditylog"
    enable = false
    topic = "soliditylog"
  }
]
```

Parameters:

- `contractevent`: Subscribes to contract events decoded using the contract's ABI when `contractParse` is enabled.
- `contractlog`: Subscribes to raw contract logs. With the default settings, raw logs corresponding to ABI-decoded contract events are excluded unless `redundancy` is enabled.
- `solidityevent`: The solidified-block counterpart of `contractevent`.
- `soliditylog`: The solidified-block counterpart of `contractlog`, with the same decoding and redundancy rules.

With `contractParse` enabled, the decoder skips ABIs or individual event definitions that exceed these limits.

- **Per ABI**: 1,024 entries, including at most 512 non-anonymous events.
- **Per event definition**: 64 inputs and 256 UTF-16 code units per event name, input name, or input type.

Subscribe to `contractlog` or `soliditylog` to receive raw logs when no definition matches.

Key Fields in Contract Events

- `transactionId`: The hash of the transaction that generated the event.
- `contractAddress`: The address of the smart contract.
- `blockNumber`: The block height at which the event was included.
- `removed`: `true` if this contract event/log is being rolled back because of a chain reorganization; otherwise `false`. `solidityevent` and `soliditylog` do not deliver rollback entries because they are emitted only after data is solidified.

For a complete list of fields, see the [ContractEventTrigger](https://github.com/tronprotocol/java-tron/blob/develop/common/src/main/java/org/tron/common/logsfilter/trigger/ContractEventTrigger.java) and [ContractLogTrigger](https://github.com/tronprotocol/java-tron/blob/develop/common/src/main/java/org/tron/common/logsfilter/trigger/ContractLogTrigger.java) source code.


###### Event Filtering

`Contract event` and `Contract log` support event filtering through the `filter` field. You can specify a block range (`fromblock` - `toblock`), specific contract addresses (`contractAddress`), or specific contract topics (`contractTopic`) to provide developers with a more efficient and precise event subscription service.

```hocon
filter = {
  fromblock = "" // The starting block number of the query range. Can be an empty string, "earliest", or a specific block number.
  toblock = "" // The ending block range of the query range. Can be an empty string, "latest", or a specific block number.
  contractAddress = [
    "" // The contract addresses you wish to subscribe to. If set to an empty string, logs/events from all contract addresses will be received.
  ]

  contractTopic = [
    "" // The contract topics you wish to subscribe to. If set to an empty string, logs/events for all contract topics will be received.
  ]
}
```

##### 4. Solidified Block Notification Events

Subscribes to real-time notifications for the latest solidified block height. This is ideal for applications that need to track the chain's finalized state.


Configuration Example:

```properties
event.subscribe.topics = [
  {
    triggerName = "solidity"
    enable = true
    topic = "solidity"
  }
]
```

Key Fields in Solidity Notification Events:

- `latestSolidifiedBlockNumber`: The block number of the newly solidified block.
- `timeStamp`: The timestamp of the solidified block.

For a complete list of fields, see the [SolidityTrigger](https://github.com/tronprotocol/java-tron/blob/develop/common/src/main/java/org/tron/common/logsfilter/trigger/SolidityTrigger.java) source code.


#### Creating a Kafka Subscription Topic

The name of the Kafka subscription topic must match the `topic` setting in the `topics` field of your `event.subscribe` configuration. For example, if you need to subscribe to `block` events and set the `topic` field in the `block` trigger to `"block"`, you must create a topic named `"block"` in Kafka to receive block events.

In a Linux environment, the command to create a Kafka topic is as follows:

```bash
bin/kafka-topics.sh --create --topic block --bootstrap-server localhost:9092
```

#### Starting the Event Subscription Node

After completing the above configuration, start the FullNode normally. `event.subscribe.enable = true` enables the event subscription feature. The legacy `--es` flag is still mapped to the same switch, but the configuration field is recommended.

```bash
java -jar build/libs/FullNode.jar -c framework/src/main/resources/config.conf
```

##### Verifying Plugin Load

You can verify that the Kafka event plugin has loaded successfully by checking the Fullnode logs:

```bash
grep -i eventplugin logs/tron.log
```

If you see a message similar to the following in the logs, the event subscription plugin has loaded successfully:

```text
[o.t.c.l.EventPluginLoader] 'your plugin path/plugin-kafka-*.zip' loaded
```

##### Verifying Event Subscription

Before starting the FullNode, find the configuration with `triggerName = "block"` in `event.subscribe.topics` and set `enable = true` and `topic = "block"`. The block event configuration example above has this subscription disabled by default.

Execute the `kafka-console-consumer.sh` script to retrieve messages from the `"block"` topic in Kafka to verify that the event subscription is successful.

In a Linux environment, the command is as follows:

```bash
bin/kafka-console-consumer.sh --topic block --from-beginning --bootstrap-server localhost:9092
```

If you see JSON-formatted output similar to the following in your console, the event subscription is successful:

```json
{
	"timeStamp": 1539973125000,
	"triggerName": "blockTrigger",
	"blockNumber": 3341315,
	"blockHash": "000000000032fc03440362c3d42eb05e79e8a1aef77fe31c7879d23a750f2a31",
	"transactionSize": 16,
	"latestSolidifiedBlockNumber": 3341297,
	"removed": false,
	"transactionList": ["8757f846e541b51b5692a2370327f4b8031125f4557f8ad4b1037d4452616d39", "f6adab7814b34e5e756170f93a31a0c3393c5d99eff11e30271916375adc7467", ..., "89bcbcd063a48ef4a5678a033acf5edbb6b17419a3c91eb0479a3c8598774b43"]
}
```


### MongoDB Plugin: Deployment and Usage

This guide is designed to help developers quickly deploy and use the TRON MongoDB event subscription plugin to achieve real-time data capture, persistent storage, and querying of on-chain events. The document covers the entire process, including system environment configuration, plugin deployment, database installation, query service setup, and API usage.

The main steps include:

- [Checking System Configuration](#recommended-system-configuration_1)
- [Understanding the System Architecture](#system-architecture-and-workflow)
- [Deploying the Event Plugin](#deploying-the-event-subscription-plugin)
- [Deploying the MongoDB](#installing-and-configuring-mongodb)
- [Deploying the Event Query Service](#deploying-the-event-query-service)
- [Starting and Verifying](#launch-and-verification)
- [Using the TRON Event Query Service API](#using-the-tron-event-query-service-api)


#### Recommended System Configuration

To ensure the efficient and stable operation of your TRON node and event service, the following configuration is recommended:

* **CPU**: 16 cores or more
* **RAM**: 32 GB or higher
* **SSD**: 2.5 TB or more
* **Operating System**: Linux or macOS


#### System Architecture and Workflow

The TRON MongoDB event subscription system consists of three core modules:

1.  **Event Subscription Plugin**: Is loaded into the TRON node, receives event data from the node, and writes it to MongoDB.
2.  **MongoDB Database**: The persistence layer for storing event data.
3.  **Event Query Service**: Provides an HTTP API for external applications to query event data.

#### Deploying the Event Subscription Plugin

##### 1. Building the Plugin

```bash
git clone https://github.com/tronprotocol/event-plugin.git
cd event-plugin
./gradlew build
```

After the build is complete, the generated plugin file will be located at:

```text
event-plugin/build/plugins/plugin-mongodb-*.zip
```

##### 2. Configuring the FullNode 

Add the following content to your FullNode's configuration file, `config.conf`:

```javascript
event.subscribe = {
  enable = true
  version = 1  
  startSyncBlockNum = 0  

  native = {
    useNativeQueue = false  
  }
  path = "/deploy/fullnode/event-plugin/build/plugins/<plugin-mongodb-x.x.x.zip>"
  server = "127.0.0.1:27017"  
  dbconfig = "eventlog|<eventlog-username>|<eventlog-password>"  
  topics = [
    {
      triggerName = "block"  
      enable = false
      topic = "block"  
      solidified = false  
    },
    {
      triggerName = "transaction"
      enable = false
      topic = "transaction"
      solidified = false
      ethCompatible = false  
    },
    {
      triggerName = "contractevent"
      enable = false
      topic = "contractevent"
    },
    {
      triggerName = "contractlog"
      enable = false
      topic = "contractlog"
      redundancy = false  
    },
    {
      triggerName = "solidity"
      enable = true  
      topic = "solidity"
    },
    {
      triggerName = "solidityevent"
      enable = false
      topic = "solidityevent"
    },
    {
      triggerName = "soliditylog"
      enable = false
      topic = "soliditylog"
      redundancy = false  
    }
  ]

  filter = {
    fromblock = ""  
    toblock = ""  
    contractAddress = ["" ]
    contractTopic = [""]
  }
}
```

**Field Descriptions**:

* `version`: The version of the event service framework. `1` indicates V2.0, while `0` indicates V1.0. If not configured, it defaults to V1.0.
* `enable`: The global event subscription switch. If `false`, event subscription is disabled and the plugin path, topics, and filter settings are not applied, unless the legacy `--es` command-line flag is also specified.
* `startSyncBlockNum`: A feature introduced in V2.0 that allows processing and pushing events from historical blocks, satisfying the need for historical data subscriptions. If `startSyncBlockNum <= 0`, this feature is disabled. If `startSyncBlockNum > 0`, the feature is enabled, and historical event synchronization will begin from the specified block height. **Note**: It is recommended to use the latest version of the event plugin when enabling this feature.
* `native.useNativeQueue`: Specifies whether to use the built-in message queue (ZeroMQ) for event subscriptions. `true` uses the built-in queue, while `false` uses the plugin. This must be set to `false`.
* `path`: The absolute path to the plugin file. Replace the `<plugin-mongodb-x.x.x.zip>` placeholder with the actual name of the ZIP file you built or downloaded, e.g., `"/deploy/fullnode/event-plugin/build/plugins/plugin-mongodb-3.0.0.zip"`. For java-tron v4.8.2 and later, the plugin package must declare `Plugin-Version` `3.0.0` or later.
* `server`: The target server address, i.e., the address and port for MongoDB, e.g., `"127.0.0.1:27017"`.
* `dbconfig`: The MongoDB database configuration in the format: `database_name|username|password`, e.g., `"eventlog|<eventlog-username>|<eventlog-password>"`.
* `topics`: Seven event types are currently supported: `block`, `transaction`, `contractevent`, `contractlog`, `solidity`, `solidityevent`, and `soliditylog`. For more details, please refer to the [Event Types](#event-types) chapter.
    * `triggerName`: The name of the trigger, which cannot be modified.
    * `enable`: Toggles the event subscription. `true` enables it, `false` disables it.
    * `topic`: The name of the collection in MongoDB that will receive the events. This can be modified.
    * `redundancy`: Only applies to `contractlog` and `soliditylog`. When `true`, the enabled log subscription also includes the raw logs of events decoded using the contract's ABI, regardless of whether the corresponding `contractevent` or `solidityevent` subscription is enabled. Defaults to `false`.
* `filter`: The criteria for filtering events.
    * `fromblock`: The starting block number of the query range. Can be `""`, `"earliest"` (to query from the genesis block), or a specific block number.
    * `toblock`: The ending block number of the query range. Can be `""`, `"latest"` (the most recent block), or a specific block number.
    * `contractAddress`: A list of contract addresses you wish to subscribe to. If set to an empty string, logs/events from all contract addresses will be received.
    * `contractTopic`: A list of contract topics you wish to subscribe to. If set to an empty string, logs/events for all contract topics will be received.


#### Installing and Configuring MongoDB

MongoDB will be used to store TRON event data. Please follow these steps to install and configure it:

##### 1. Installing MongoDB

First, create an installation directory for MongoDB, then download and extract the installation package:

```bash
mkdir /home/java-tron
cd /home/java-tron
curl -O https://fastdl.mongodb.org/linux/mongodb-linux-x86_64-4.0.4.tgz
tar zxvf mongodb-linux-x86_64-4.0.4.tgz
mv mongodb-linux-x86_64-4.0.4 mongodb
```

##### 2. Setting Environment Variables

To simplify subsequent operations, please set the environment variables for MongoDB:

```bash
export MONGOPATH=/home/java-tron/mongodb/
export PATH=$PATH:$MONGOPATH/bin
```

##### 3. Configuring MongoDB

Create the log and data directories for MongoDB and create the configuration file `mgdb.conf`:

```bash
mkdir -p /home/java-tron/mongodb/{log,data}
cd /home/java-tron/mongodb/log/ && touch mongodb.log && cd -
vim /home/java-tron/mongodb/mgdb.conf
```

Write the following content into the `mgdb.conf` file. Ensure that `dbpath` and `logpath` use absolute paths:

```text
dbpath=/home/java-tron/mongodb/data
logpath=/home/java-tron/mongodb/log/mongodb.log
port=27017
logappend=true
fork=true
bind_ip=0.0.0.0
auth=true
wiredTigerCacheSizeGB=2
```

Important Configuration Notes:

* `bind_ip=0.0.0.0`: Must be configured to `0.0.0.0`; otherwise, remote connections will be rejected.
* `wiredTigerCacheSizeGB`: This parameter must be configured to prevent Out Of Memory (OOM) issues.

##### 4. Starting MongoDB

Start the MongoDB service using the configuration file:

```bash
mongod --config /home/java-tron/mongodb/mgdb.conf &
```

##### 5. Creating Admin and Database Users

Connect to MongoDB to create an administrative user, then create the database and user for the event subscription service:

```text
mongo
use admin
db.createUser({user:"<admin-username>",pwd:"<admin-password>",roles:[{role:"root",db:"admin"}]})

db.auth("<admin-username>", "<admin-password>")
use eventlog
db.createUser({user:"<eventlog-username>",pwd:"<eventlog-password>",roles:[{role:"dbOwner",db:"eventlog"}]})
```


#### Deploying the Event Query Service

The Event Query Service provides an HTTP interface for querying event data stored in MongoDB. This service requires a Java environment.

**Note**: Please use JDK 8 (latest minor version recommended) on x86_64 architecture and JDK 17 on arm64 architecture.

##### 1. Downloading the Source Code

Clone the `tron-eventquery` project source code:

```bash
git clone https://github.com/tronprotocol/tron-eventquery.git
cd tron-eventquery
```

##### 2. Building the Service

Download and use Maven to build the `tron-eventquery` service:

```bash
wget https://archive.apache.org/dist/maven/maven-3/3.5.4/binaries/apache-maven-3.5.4-bin.tar.gz --no-check-certificate
tar zxvf apache-maven-3.5.4-bin.tar.gz
export M2_HOME=$HOME/maven/apache-maven-3.5.4
export PATH=$PATH:$M2_HOME/bin
mvn --version
mvn package
```

Upon successful execution, a JAR package will be generated in the `tron-eventquery/target` directory, and a `config.conf` file will be created in the `tron-eventquery/` directory. 

**Note: The configuration below is for reference only. In a production environment, please ensure you set a strong password for MongoDB and avoid using hardcoded plaintext passwords.**

An example of the configuration file content is shown below:

```text
mongo.host=127.0.0.1
mongo.port=27017
mongo.dbname=eventlog
mongo.username=${MONGO_USERNAME}  # Example: tron
mongo.password=${MONGO_PASSWORD}  # MUST be a strong password in production
mongo.connectionsPerHost=8
mongo.threadsAllowedToBlockForConnectionMultiplier=4
```

Please modify `mongo.host`, `mongo.port`, `mongo.dbname`, `mongo.username`, and `mongo.password` according to your MongoDB configuration.

##### 3. Starting the TRON Event Query Service

Start the `tron-eventquery` service and create the indexes:

```bash
sh deploy.sh
sh insertIndex.sh
```

**Note**: The default port is `8080`. To change it, edit the `deploy.sh` script. For example:

```bash
nohup java -jar -Dserver.port=8081 target/troneventquery-1.0.0-SNAPSHOT.jar 2>&1 &
```


#### Launch and Verification

After completing the deployment steps, you can start the TRON FullNode and verify that the event subscription service is working correctly.

##### 1. Starting the FullNode

**Important**: Before starting the FullNode, ensure that the MongoDB service has been started successfully.

The command to start the FullNode is as follows. Make sure the configuration contains `event.subscribe.enable = true`.

```bash
java -jar build/libs/FullNode.jar -c framework/src/main/resources/config.conf
```

For information on installing a FullNode, please refer to the [Deploying a FullNode](../using_javatron/installing_javatron.md) documentation.

##### 2. Verifying Plugin Load

You can verify that the event plugin has loaded successfully by checking the FullNode logs:

```bash
tail -F logs/tron.log | grep -i eventplugin
```

If you see a message similar to the following, the plugin has loaded successfully:

```text
o.t.c.l.EventPluginLoader 'your plugin path/plugin-mongodb-*.zip' loaded
```

##### 3. Verifying Data Persistence in MongoDB

The configuration above enables only `solidity` events and sets `topic = "solidity"`, so the plugin writes these events to the `solidity` collection in MongoDB. The node automatically generates events for newly solidified blocks. Run the following commands to connect to MongoDB and query the `solidity` collection to verify that the event data has been stored:

```bash
mongo 127.0.0.1:27017
use eventlog
db.auth("<eventlog-username>", "<eventlog-password>")
show collections
db.solidity.find()
```

If data is returned, it means the data has been stored successfully. Otherwise, please review the FullNode logs to troubleshoot the issue.


#### Using the TRON Event Query Service API

The TRON Event Query Service provides a series of HTTP API endpoints for querying event data stored in MongoDB. For details on the specific APIs and their usage, please refer to the [Event Query Service HTTP API documentation](https://github.com/tronprotocol/tron-eventquery?tab=readme-ov-file#main-http-service).



## Built-in Message Queue Subscription (ZeroMQ)

The java-tron node includes a built-in **ZeroMQ** message queue that provides a lightweight event streaming service. This method requires no external plugins and is ideal for use cases that demand high real-time event delivery but do not require event persistence, such as rapid prototyping and testing.

This method has the following advantages:

- **No Plugin Deployment**: Subscriptions are established by connecting directly to a TRON node.
- **Low Latency**: Optimized for real-time event streaming.
- **Lightweight**: Well-suited for rapid development and testing environments.

Therefore, if you need to connect to an event stream quickly and efficiently without requiring persistent storage, the **built-in ZeroMQ message queue** is the ideal lightweight choice. This guide explains how to subscribe to events using this method.

### Configuring the Node

To enable event subscriptions via java-tron's built-in ZeroMQ, you must enable the feature in the node's configuration file.

```properties
event.subscribe = {
  enable = true
  native = {
    useNativeQueue = true  
    bindport = 5555  
    sendqueuelength = 1000  
  }

  ......
 
  topics = [
    {
      triggerName = "block"  
      enable = true
      topic = "block"  
    },
    ......
  ]
}
```

* `native.useNativeQueue`: `true` to use the built-in message queue, `false` to use event plugins.
* `enable`: The global event subscription switch. It must be `true` for the built-in queue to publish events, unless the legacy `--es` command-line flag is also specified.
* `native.bindport`: The port that the ZeroMQ publisher binds to. In this example, it is `5555`, so the subscriber should connect to the publisher address `"tcp://127.0.0.1:5555"`.
* `native.sendqueuelength`: The maximum number of messages ZeroMQ can queue for each subscriber. A slow subscriber may miss messages when its queue is full. For values of `0` or less, the node uses the default of 1,000 messages.
* `topics`: The subscribed [Event Types](#event-types), such as block types, transaction types, etc.

Historical event replay is also available with ZeroMQ when using event service framework V2.0. Set `event.subscribe.version = 1` and `event.subscribe.startSyncBlockNum` to a positive starting block height for historical replay. Historical replay processes blocks with heights below the node's latest solidified block height. The node must have the historical data required to generate the subscribed events. Events are regenerated from blockchain data stored locally on the node and published through ZeroMQ.

### Starting the Node

The event subscription service is disabled by default and should be enabled with `event.subscribe.enable = true` in `config.conf`. The startup command is:

```bash
java -jar build/libs/FullNode.jar -c framework/src/main/resources/config.conf
```

### Preparing the Event Subscription Script

This guide uses Node.js as an example to demonstrate how to subscribe to events.

First, install the `ZeroMQ` library:

```bash
npm install zeromq@5
```

Next, write the subscriber code:

```javascript
// subscriber.js
var zmq = require("zeromq");
var sock = zmq.socket("sub");

sock.connect("tcp://127.0.0.1:5555");
sock.subscribe("block");
console.log("Subscriber connected to port 5555");

sock.on("message", function(topic, message) {
  console.log(
    "received a message related to:",
    Buffer.from(topic).toString(),
    ", containing message:",
    Buffer.from(message).toString()
  );
});
```

This example connects the subscriber to the node's event publisher and subscribes to `block` events.

### Starting the Subscriber

The Node.js startup command is as follows:

```bash
node subscriber.js

> Subscriber connected to port 5555
```

When the node produces a new block, the subscriber will receive the block event, and the output will look like this:

```text
received a message related to: blockTrigger, containing message: {"timeStamp":1678343709000,"triggerName":"blockTrigger","blockNumber":1361,"blockHash":"00000000000005519b3995cd638753a862c812d1bda11de14bbfaa5ad3383280","transactionSize":0,"latestSolidifiedBlockNumber":1361,"removed":false,"transactionList":[]}
received a message related to: blockTrigger, containing message: {"timeStamp":1678343712000,"triggerName":"blockTrigger","blockNumber":1362,"blockHash":"0000000000000552d53d1bdd9929e4533a983f14df8931ee9b3bf6d6c74a47b0","transactionSize":0,"latestSolidifiedBlockNumber":1362,"removed":false,"transactionList":[]}
```
