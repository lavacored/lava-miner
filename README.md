
# Lava Miner — Official Mining Guide (Linux)

# For Windows - download first release (https://github.com/lavacored/lava-miner/releases/tag/v0.1.0)


## 1. Install Dependencies

```bash
sudo apt update && sudo apt install -y \
git build-essential autoconf automake libtool \
pkg-config libboost-all-dev libevent-dev libssl-dev
```

## 2. Download Lava Core

```bash
git clone https://github.com/lavacored/lava-core.git
cd lava-core

./autogen.sh
./configure
make -j$(nproc)
```

## 3. Download Lava Miner

```bash
git clone https://github.com/lavacored/lava-miner.git
cd lava-miner
```

## 4. Prepare HDD Storage

```bash
sudo mkdir -p /mnt/lava
sudo chown -R $USER:$USER /mnt/lava

df -h /mnt/lava
```

## 5. Generate Mining Plots

Example of the proposed plotting command:

```bash
./lava-plotter \
  --directory /mnt/lava \
  --capacity 1000
```

## 6. Start Lava Core Node

Example commands (subject to CLI implementation):

```bash
./lava-minerd -daemon
```

Check synchronization:

```bash
./lava-cli getblockchaininfo
```

## 7. Start SOLO Mining

Replace `YOUR_LAVA_WALLET_ADDRESS` and `YOUR_NODE_PORT` with your actual configuration.

Proposed miner command:

```bash
./lava-miner \
  --mode solo \
  --node 127.0.0.1:YOUR_NODE_PORT \
  --wallet YOUR_LAVA_WALLET_ADDRESS \
  --plots /mnt/lava \
  --threads 4
```

## 8. Mining

Your miner scans HDD plots, calculates proofs, and competes to produce blocks.

Successfully mined blocks are rewarded according to Lava Core consensus rules.

**Note:** Plot generation, daemon, wallet and miner commands above are proposed CLI examples, not yet verified executable commands. Actual usage depends on implementation.

---

**Official Repositories:**

- Lava Core: https://github.com/lavacored/lava-core
- Lava Miner: https://github.com/lavacored/lava-miner
