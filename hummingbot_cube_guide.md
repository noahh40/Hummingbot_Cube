
# 🐍 Hummingbot Setup Guide for Cube Exchange

This guide helps you run Hummingbot to generate volume on Cube Exchange by placing market-making orders.  
We’ll walk you through the full setup on **macOS** and **Windows**.

---

## 🧰 Prerequisites

- [Docker Desktop](https://www.docker.com/products/docker-desktop/)  
- (Optional but recommended) [Git](https://git-scm.com/)  
- A Cube Exchange account with:
  - ✅ API Key (UUID format)
  - ✅ API Secret (64-character string)
  - ✅ Subaccount ID (integer)

You can generate these from the Cube dashboard → **Account → API Keys**

---

## 🍎 macOS Setup

### Step 1: Install Docker

Install and start Docker Desktop:  
```bash
open -a Docker
```

(Optional) Upgrade Docker Compose:
```bash
brew update
brew upgrade --cask docker
```

---

### Step 2: Clone and Build Hummingbot

```bash
git clone https://github.com/hummingbot/hummingbot.git
cd hummingbot
docker compose up --build -d
```

---

### Step 3: Launch Hummingbot

```bash
docker exec -it hummingbot bash
conda activate hummingbot
python bin/hummingbot.py
```

---

### Step 4: Connect to Cube

Inside the Hummingbot CLI:

```text
config connect cube
```

Enter your:
- Cube API Key
- Cube Secret Key
- Cube Subaccount ID

---

### Step 5: Create a Strategy

```text
create
```

Choose:
- Strategy: `pure_market_making`
- Market: (e.g. `SOL-USDT`)
- Order amount: (e.g. `0.1`)
- Bid spread: `0.00001`
- Ask spread: `0.00001`
- Order refresh time: `60`

💡 These parameters place tight spreads and refresh orders every 60 seconds.  
You can adjust these to help your orders get filled faster.

---

### Step 6: Start the Bot

```text
start
```

You're live! The bot will begin quoting and updating orders.

---

## 🪟 Windows Setup

### Step 1: Install Docker + Git

- [Docker Desktop for Windows](https://www.docker.com/products/docker-desktop/) (enable WSL2 when prompted)
- [Git for Windows](https://git-scm.com/)

---

### Step 2: Clone and Run

```bash
git clone https://github.com/hummingbot/hummingbot.git
cd hummingbot
docker compose up --build -d
```

---

### Step 3: Enter Hummingbot

```bash
docker exec -it hummingbot bash
conda activate hummingbot
python bin/hummingbot.py
```

---

### Step 4: Connect to Cube

```text
config connect cube
```

Enter your Cube API key, secret, and subaccount ID.

---

### Step 5: Set Strategy Parameters

```text
create
```

Set:
- Bid/ask spread: `0.00001`
- Order refresh: `60 seconds`

---

### Step 6: Run the Bot

```text
start
```

Done!

---

## 🔄 Managing the Bot

- Stop the bot anytime with:
  ```text
  exit
  ```

- Shut down the container:
  ```bash
  docker compose down
  ```

- Reopen later:
  ```bash
  docker compose up -d
  docker exec -it hummingbot bash
  conda activate hummingbot
  python bin/hummingbot.py
  ```

---

## 💡 Tips

- Smaller spreads = more fills, less profit per trade.
- Refresh time controls how often orders are replaced.
- Experiment with different parameters to optimize performance.

---

Need help? Reach out in the [Cube Exchange Discord](https://discord.gg/cubeexchange).
