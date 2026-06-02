# SecCoin (SCC) — Privacy-First Layer 1 Blockchain

SecCoin (SCC) is an innovative, privacy-centric Layer 1 blockchain built from scratch in Rust. It is designed to empower everyday users by enabling energy-efficient mining on personal hardware, maintaining zero transaction fees, and ensuring strict cryptographic anonymity.

---

## 🎯 Vision & Core Philosophy

The primary mission of SecCoin is to democratize blockchain technology and return the power of decentralized consensus back to individual peers. In an era dominated by industrial mining farms and centralized ASIC conglomerates, SecCoin guarantees a level playing field. 

We firmly believe that a truly decentralized digital currency must be accessible to anyone with a standard personal computer, completely free of network fee barriers, and fully private by default.

---

## ✨ Key Features

* **ASIC-Resistant CPU Mining:** Powered by the lightweight and highly optimized Blake3 hashing algorithm, making mining profitable and efficient on standard consumer CPUs.
* **Zero-Fee Ecosystem:** Peer-to-peer value transfer completely free of transaction or network gas fees.
* **LSAG Ring Signatures:** Advanced cryptographic ring signatures that obscure the identity of the sender, making transactions untraceable and fully private.
* **Lightweight Storage:** Built using `redb`, a pure-Rust embedded database, ensuring exceptional speed and a minimal storage footprint for node operators.
* **Built in Rust:** A highly secure, memory-safe, and high-performance concurrency framework.

---

## 🛠️ How to Build and Mine

### Prerequisites
Ensure you have the latest Rust toolchain installed on your operating system.

### Running a Main Node
To initialize the blockchain, generate the genesis block, and start local CPU mining, run the following command:
```cmd
cargo run --release -- --data-dir C:\seccoin_data

### How to Mine with Us (Join the Network)
If you want to connect to our main node and start mining SecCoin (SCC) using your CPU, open your CMD/Terminal inside the project folder and run the following command:

```cmd
cargo run --release -- --boot-peer "/ip4/YOUR_MAIN_NODE_IP/tcp/9000/p2p/YOUR_MAIN_NODE_PEER_ID" --data-dir ./miner_data