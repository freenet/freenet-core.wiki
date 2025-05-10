# Debugging with Network Monitor

## Network Monitor Setup

To effectively use the network monitor for debugging and observing network operations, you need to start two main components: the metrics server and the network monitor UI.

### Prerequisites
Whle the last changes are not yet merged into the main branch, you can still use the network monitor with the latest changes from the `add-update-op-to-network-monitor` branch.

To compile the freenet binary with the latest changes, follow these steps:
1.  Checkout to the `add-update-op-to-network-monitor` branch:
    ```bash
    git checkout add-update-op-to-network-monitor
    ```
2.  Updated the fdev cargo.toml to compile the freenet from the local path:
    ```toml
    freenet = { path = "../core"}
    ```
3.  Build the project:
    ```bash
    cargo build --path crates/core
    cargo build --path crates/fdev
    ```

### Start Metrics Server

*Instructions on how to start the metrics server.*
```bash
fdev network-metrics-server
```

You must see the following:
![image](https://github.com/user-attachments/assets/0800a704-5cec-4231-bed4-e3a8e201773d)

### Start Network Monitor UI

*Instructions on how to start the network monitor UI.*
```bash
# 1. Move to thenetwork-monitor directory inside freenet-core
cd freenet-core/network-monitor
# 2. Use npm to install dependencies
npm install
# 3. Start the metrics server
npm start
```

Once the network monitor UI is running, it should open the UI in your default web browser. You should see:
![image](https://github.com/user-attachments/assets/7ca6b9bd-a41b-4298-a47d-d8f226a56efe)

**Important Note:** Nothing will be visualized in the network monitor until operations related to contracts begin to execute on the network.

## Using Network Monitor to Debug and Verify Test Behavior

(Example with the ping app test)

This section focuses on using the network monitor to debug and verify the behavior of tests, specifically for the ping application.

Once the netowrk monitor server and UI are running, you can start executing tests that involve network operations. The network monitor will capture and visualize these operations in real-time.

1. First run the ping application test:
```bash
RUST_LOG=debug cargo test test_ping_multi_node --package freenet-ping-app --test run_app -- --nocapture
```

2. Once the test is running, switch to the network monitor UI. You should see operations being visualized in real-time.
![image](https://github.com/user-attachments/assets/91382ab6-9bae-450a-89d6-5e89ecc495a9)

3. **Analyzing the Visualization**:
    *   **Cached contracts**: Observe the contracts that are cached in the network:
    ![image](https://github.com/user-attachments/assets/60dce4a3-e167-4675-96ca-777734dc45f1)
    Clicking in the contract key will show you the contract details:
    ![image](https://github.com/user-attachments/assets/0790d58f-0507-494f-88bc-2d32e686a156)
    *   **Transactions**: See all transactions that are being executed:
    ![image](https://github.com/user-attachments/assets/2a9f3e2a-b642-4b7c-bd6c-1e95ce459e37)
    ![image](https://github.com/user-attachments/assets/7a6339b7-5ecf-465b-abdf-6e87efe592bd)
    Clicking in the transaction ID will show you the transaction details:
    ![image](https://github.com/user-attachments/assets/5926fc0e-759a-4620-a116-ccfbae2c0afe)
    Inside the detail page you can filter by the requester, target, change type... only by clicking over the field you want to filter.

4. **Current UI Issues**: 
 * The connections visualization is not working properly, not all connections are shown. This is a known issue and will be fixed in the future.
 * Some transactions apper duplicated. This is a known issue and will be fixed in the future.

## Using the Network Monitor on a Locally Raised Network

This section focuses on using the network monitor with a network simulation running locally on your local machine.

### Prerequisites
* The network monitor and the metrics server must be running before starting the network simulation. 
* To ensure other metrics are not shown in the network monitor, you can restart it.

### 1. Start the Network Simulation
*Instructions on how to start the network simulation.*
```bash
# 1. Move to the scripts folder
cd freenet-core/scripts
# 2. Start the network simulation
make -f local-network.mk clean
make -f local-network.mk setup
make -f local-network.mk start
```

It will run a local network with 1 gw and 1 node. You can run more nodes using the makefile commands.

### 2. Run the Ping Application
*Instructions on how to run the ping application.*
```bash
# 1. Move to the ping app folder
cd freenet-core/apps/freenet-ping
# 2. Install the app
make -f run-ping.mk install # It outputs the contract hash to use it in the next step
# 3. Run the ping app publishing the contract in the gw
freenet-ping --tag test --code-key GENERATED_HASH --put-contract --node-id gw --host 127.0.0.1:3001 --log-level INFO --frequency 5000ms --ttl 7200ms
# 4. Run the ping app in the node
freenet-ping --tag test --code-key 616kKaMYL8FFvMkvrTsgEHHQ8smJY5JUBmevQT8ZEQqG --node-id n1 --host 127.0.0.1:3002 --log-level INFO --frequency 5000ms --ttl 7200ms
```
### 3. Visualize the behavior in the Network Monitor
In the same way as in the previous section, you can visualize the behavior of the ping application in the network monitor. You should see operations being visualized in real-time.