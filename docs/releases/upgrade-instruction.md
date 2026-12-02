# java-tron Node Upgrade Guide

This guide provides detailed instructions on how to safely upgrade your java-tron node to the latest version.

For **mandatory upgrades**, it is crucial to strictly follow this guide to complete the deployment. For **optional upgrades**, you may choose whether to upgrade based on your specific needs.

* For standard nodes, please refer to the [Standard Node Upgrade Process](#standard-node-upgrade-process).
* For block-producing nodes configured with a primary/backup setup, please follow the [Primary/Backup Node Upgrade Guide](#primary-backup-node-upgrade-guide).


## Standard Node Upgrade Process { #standard-node-upgrade-process }

All FullNodes, including block-producing Super Representative nodes, should follow these steps to complete the upgrade.

### Step 1: Prepare the New Version Package { #prepare-the-new-version-package }

You can either download the compiled java-tron executable directly or download the new version's source code and compile it yourself to obtain the new executable file. Please perform the following operations in a directory outside of the current java-tron running directory.

#### Option 1: Download the Executable (Recommended)

1. Visit the [java-tron GitHub Releases](https://github.com/tronprotocol/java-tron/releases) page and download the latest executable for your system architecture: `FullNode-x64.jar` for x86-64 or `FullNode-aarch64.jar` for ARM64. After verifying its signature, rename the downloaded file to `FullNode.jar` for use in the subsequent steps.
2. **Security Check**: To ensure the integrity and security of the file, it is essential to perform a signature verification on the downloaded JAR file according to the [java-tron Signature Verification](signature_verification.md) guide.


#### Option 2: Compile from Source Code

1. Clone the `java-tron` repository and check out the target release tag. Replace `GreatVoyage-vx.x.x` with the actual tag of the release you want to build.

    ```bash
    # clone the repository
    git clone https://github.com/tronprotocol/java-tron.git

    # Check out the target release tag
    cd java-tron
    git switch --detach GreatVoyage-vx.x.x
    ```

2. Run the build command. Upon successful compilation, the new executable file, `FullNode.jar`, will be generated in the `build/libs/` directory.

    ```bash
    ./gradlew clean build -x test
    ```

### Step 2: Stop the Running Node

> **Note**: If this is your first time deploying the node, please skip directly to [Step 5: Start the Node](#start-the-node).

1. Use the following command to find the `PID` of the java-tron process.

    ```bash
    ps -ef | grep java
    ```

2. Stop the node process.

    ```bash
    kill -15 <PID>
    ```

3. Wait until the node process has fully exited before proceeding to the backup step. Replace `<PID>` with the same process ID used above, and run the command as the user who started the node.

    ```bash
    while kill -0 <PID> 2>/dev/null; do
      sleep 1
    done
    ```

### Step 3: Back Up Critical Data { #back-up-critical-data }

A full backup is strongly recommended before upgrading. After confirming that the node has fully stopped, back up the following files and data in the specified order.

The commands below assume that `FullNode.jar` and `config.conf` are in the current working directory. Adjust the paths to match the executable and configuration file used by your node.

1. **Back up the current executable file**

    ```bash
    mv FullNode.jar "FullNode.jar.$(date '+%Y%m%d%H%M%S')"
    ```

2. **Back up the node's database directories**

    The command below assumes the default `output-directory` location. If your node uses `-d` or `--output-directory`, adjust the path accordingly. Ensure that the backup includes all database files used by your node.

    ```bash
    tar cvzf "output-directory.$(date '+%Y%m%d%H%M%S').tar.gz" output-directory
    ```

3. **Back up the current configuration file**

    ```bash
    mv config.conf "config.conf.$(date '+%Y%m%d%H%M%S')"
    ```

This ensures that if the upgrade fails, you can quickly roll back to the previous version using the backup.

### Step 4: Replace Old Files

After preparing the new version of the executable file and backing up the original node data, follow these steps to replace the old files:

1. Ensure that the executable path used by your node's startup command or service configuration points to the new `FullNode.jar` obtained in [Step 1](#prepare-the-new-version-package). If the new JAR was prepared elsewhere, copy it to that path.
2. Review and update the configuration file. You can use either approach:

    - **Start from the template and merge your custom settings (recommended).** Replace your configuration file with the `config.conf` template for the same network, then merge the supported custom settings from your backed-up configuration into it.
    - **Update your existing configuration file.** Copy your backed-up configuration file back to its original path, then add or adjust settings according to the configuration differences and release instructions.

        For example, if your backup is named `config.conf.20261021153000`, restore a copy with:

        ```bash
        cp config.conf.20261021153000 config.conf
        ```

        Replace the example backup filename with your actual backup filename. Edit the restored `config.conf` and keep the backup unchanged.

    For either approach, review the release notes and compare your configuration with the current `config.conf` (`framework/src/main/resources/config.conf`) and `reference.conf` (`common/src/main/resources/reference.conf`). `reference.conf` supplies fallback defaults and documents supported parameters, including optional settings shown only as commented examples. `config.conf` is a deployment template containing commonly used settings and operational overrides.
  
> **Note on the Database**: The existing database in the working directory can be used as-is. Alternatively, you may restore from a pre-built [database snapshot](../using_javatron/backup_restore.md).

### Step 5: Start the Node { #start-the-node }

#### Super Representative Node (Block-Producing Node)

For Block-Producing Node, please refer to [Starting a Block Production Node](../using_javatron/installing_javatron.md#starting-a-block-production-node)
    
#### Regular FullNode

For Regular FullNode, please refer to [Starting a FullNode on the TRON main network](../using_javatron/installing_javatron.md#starting-a-fullnode-on-the-tron-main-network) 

### Step 6: Verify and Monitor

1.  **Wait for Node Synchronization**: After the node starts, it will begin to synchronize block data. Please wait patiently for it to catch up to the latest block height of the network.
2.  **Check the Logs**: Monitor the log output to ensure the node is running normally and without any error messages.
3.  **Confirm Synchronization Status**: Compare your node's latest block height with the current TRON Mainnet height. Confirm that the heights are close and that your node continues to process new blocks.

    - To query local node block height, call the `/wallet/getnowblock` API:

        ```bash
        curl http://127.0.0.1:8090/wallet/getnowblock
        ```

    - To check the real-time block height of the Mainnet, use the [TRONSCAN](https://tronscan.org) block explorer.

4.  **Verify the Running Version**: Call `/wallet/getnodeinfo` and confirm that `configNodeInfo.codeVersion` matches the version number of the release you intended to install (e.g. `4.8.2.4` for release tag `GreatVoyage-v4.8.2.4`). Use `codeVersion` for this check; `versionNum` contains the internal version code.

    ```bash
    curl http://127.0.0.1:8090/wallet/getnodeinfo
    ```

**Contingency Plan**: If you encounter any issues during the upgrade process that prevent the node from starting or running correctly, immediately use the data backed up in [Step 3](#back-up-critical-data) to restore the previous version. Please submit a GitHub Issue or report the problem to the TRON community for assistance.

-----

## Primary/Backup Node Upgrade Guide { #primary-backup-node-upgrade-guide }

This section applies to block-producing FullNodes configured with `node.backup` for the same witness account. Use a rolling upgrade strategy to upgrade these nodes.

1.  **Upgrade the Backup Node**
      * First, perform all the steps in the [Standard Node Upgrade Process](#standard-node-upgrade-process) on the Backup Node.
2.  **Perform the Switchover**
      * After confirming that the Backup Node has been successfully upgraded and has completed block synchronization, stop the process on the **Master Node**.
      * Wait for the Backup Node to take over block production and verify that it produces blocks when scheduled before proceeding.
3.  **Upgrade the Original Master Node**
      * After confirming that the original Backup Node is producing blocks stably, perform the [Standard Node Upgrade Process](#standard-node-upgrade-process) on the original Master Node.
      * **Error Handling**: If the original Backup Node, now producing blocks, fails during this period, immediately abort the upgrade and restart the original Master Node to restore service. At the same time, please save the complete logs from the failed node for troubleshooting. For further support, please submit a GitHub Issue with the relevant logs or report it to the community.
4.  **Restore the Primary/Backup Architecture**
      * After the original Master Node has been upgraded, started, and fully synchronized, stop the original Backup Node, which is currently producing blocks.
      * Wait for the original Master Node to resume block production and verify that it produces blocks when scheduled before proceeding.
5.  **Restart the Backup Node**
      * Finally, restart the upgraded Backup Node to restore it to its backup status. This completes the entire primary/backup upgrade process.
