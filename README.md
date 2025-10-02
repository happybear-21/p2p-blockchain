## Blockchain Peer-to-Peer Network Example
### Overview

Blockchains rely on communication and synchronization between multiple nodes (peers) to maintain a consistent and decentralized ledger. This example showcases peer-to-peer communication by running multiple instances of the blockchain node that connect and broadcast the blockchain state among themselves.

### Running the Example

To observe the network propagation in action, open **multiple terminals** and run the following commands:

1. **First Terminal (Bootstrap Node)**

   ```bash
   go run main.go -secio -l 10000
   ```

2. **Second Terminal (Connects to First Node)**

   ```bash
   go run main.go -l 10001 -d /ip4/127.0.0.1/tcp/10000/ipfs/<PeerID_of_First_Node> -secio
   ```

3. **Third Terminal (Connects to Second Node)**

   ```bash
   go run main.go -l 10002 -d /ip4/127.0.0.1/tcp/10001/ipfs/<PeerID_of_Second_Node> -secio
   ```

> **Note:** The `<PeerID_of_First_Node>` and `<PeerID_of_Second_Node>` are unique peer IDs displayed in the terminal output when running the nodes. Replace these placeholders with the actual peer IDs shown to establish connections properly.

Once connected, each terminal will prompt you to enter the BPM (Beats Per Minute) value, similar to the Proof of Work blockchain example. The entered block data will be broadcasted and synchronized across all connected peers in real-time.

### Important

* Keep all terminals open to maintain network connectivity.
* Each node will synchronize its blockchain state with connected peers, demonstrating real-time propagation across the network.
