# ArcEsp32Nanorelay
Arc ESP32 NanoRelay is a working IoT micro-commerce demo where any user or software agent can toggle a physical ESP32 relay by sending a 0.001 USDC Circle Nanopayment on Arc Testnet. It demonstrates per-action pricing, programmable USDC, and real-time machine-to-machine payments for physical device control.
# Arc ESP32 NanoRelay

**Physical ESP32 relay control with 0.001 USDC Circle Nanopayments on Arc Testnet.**

Arc ESP32 NanoRelay is a hackathon demo that connects programmable USDC payments to a real hardware action. A buyer sends a **0.001 USDC Circle Nanopayment** on **Arc Testnet**, the backend verifies the payment, and relay 1 on an ESP32 relay board toggles ON or OFF.

The project demonstrates a simple but powerful idea:

```text
1 verified nanopayment = 1 physical device action
```

## Technologies Used

- **Arc Testnet** - blockchain network used for USDC settlement
- **USDC** - payment asset for each relay action
- **Circle Gateway** - buyer-side funded balance for nanopayments
- **Circle Nanopayments** - low-value payment flow for sub-cent actions
- **x402-style protected endpoint** - paid HTTP endpoint for relay control
- **ESP32** - physical microcontroller connected to a relay board
- **4-channel relay module** - hardware output controlled by the ESP32
- **Node.js / Express** - nanopayment API service
- **Python** - hardware event consumer and ESP32 relay controller
- **Redis** - queue between payment verification and hardware execution
- **Docker Compose** - local service orchestration

## What the Project Does

The project exposes a paid API endpoint:

```text
POST /arc/relay/1/toggle
```

The endpoint requires a valid **0.001 USDC Circle Nanopayment**. When the payment is accepted, the system sends a command to the ESP32 board and toggles relay 1.

Sending the command once turns the relay ON. Sending another paid command turns it OFF.

## Why This Fits the Hackathon

The Nano Payments on Arc challenge asks for economically viable transactions using **USDC and Nanopayments**.

Arc ESP32 NanoRelay directly demonstrates that model:

- **Price per action:** `0.001 USDC`
- **Requirement fit:** below `$0.01` per action
- **Network:** Arc Testnet
- **Payment technology:** Circle Nanopayments
- **Use case:** real-time machine-to-machine micro-commerce
- **Physical result:** a real ESP32 relay toggles after payment

This is not only a payment demo. It is a working example of how a machine can expose an individual physical capability as a paid endpoint.

## System Flow

```text
Buyer Wallet
   |
   | Arc Testnet USDC
   v
Circle Gateway
   |
   | 0.001 USDC Circle Nanopayment
   v
Protected API Endpoint
   |
   | verified payment event
   v
Redis Queue
   |
   | relay command
   v
Python Hardware Controller
   |
   | websocket command
   v
ESP32 Relay Board
   |
   v
Relay 1 toggles ON/OFF
```

## Architecture

The project is split into three runtime services:

| Service | Role |
|---|---|
| `arc-nanopayments` | Node.js service that exposes the paid endpoint and verifies Circle Nanopayments |
| `python` | Python service that consumes verified payment events and controls the ESP32 relay |
| `redis` | Queue used to pass relay events from the payment service to the hardware service |

The services run together with Docker Compose.

## Payment Configuration

| Setting | Value |
|---|---|
| Chain | `arcTestnet` |
| Chain ID | `5042002` |
| Payment network | `eip155:5042002` |
| Price per relay action | `0.001 USDC` |
| Target relay | `Relay 1` |
| Seller wallet | `0xe6B9Eecd21B059F048813d61F6Ff84e99033E1bD` |
| Arc Nanopayments service port | `8010` |

The buyer wallet private key is provided locally through an environment variable and is not committed:

```bash
export ARC_BUYER_PRIVATE_KEY=0x...
```

## Running the Demo

Start the services:

```bash
docker-compose up -d redis python arc-nanopayments
```

Check running containers:

```bash
docker-compose ps
```

Check the nanopayment service:

```bash
docker-compose exec arc-nanopayments node -e "fetch('http://localhost:8010/health').then(r=>r.text()).then(console.log)"
```

Check buyer and Gateway balances:

```bash
docker-compose exec -e ARC_BUYER_PRIVATE_KEY=$ARC_BUYER_PRIVATE_KEY arc-nanopayments npm run balances
```

Deposit testnet USDC into Circle Gateway:

```bash
docker-compose exec -e ARC_BUYER_PRIVATE_KEY=$ARC_BUYER_PRIVATE_KEY arc-nanopayments npm run deposit
```

Toggle relay 1:

```bash
docker-compose exec -e ARC_BUYER_PRIVATE_KEY=$ARC_BUYER_PRIVATE_KEY arc-nanopayments npm run pay
```

Run the same command again to toggle relay 1 back.

## Demo Evidence

The prototype was tested with a funded Arc Testnet buyer wallet and a real ESP32 relay board.

Observed behavior:

```text
Payment 1 -> Relay 1 ON
Payment 2 -> Relay 1 OFF
```

Example accepted nanopayment event:

```text
payer=0x373b332b12e3d6bbc4214029f5c317af4fc7919f
amount=0.001 USDC
network=eip155:5042002
relay=1
transaction=501f1d00-bdd0-431e-9d40-b81fc7c6010e
```

Second accepted nanopayment event:

```text
payer=0x373b332b12e3d6bbc4214029f5c317af4fc7919f
amount=0.001 USDC
network=eip155:5042002
relay=1
transaction=806be9ed-881d-4499-abcb-5c33150f8514
```

Example Arc Testnet Gateway funding transactions:

- Approval transaction: `0x212600aa7d52910ac32593e691e9b997dc446f45f2aaf27f8d391fd033a58c21`
- Deposit transaction: `0x20edef0787209c558bab8630e32dcc6a0b0c4d5897376c2704c30454988d0698`

## Economic Rationale

A relay toggle is a tiny economic event. It may be valuable, but only at a very small price.

Traditional payment rails make this difficult:

- card fees can exceed the price of the action
- minimum payment sizes force subscriptions or bundles
- settlement is not designed for machine-speed physical actions
- gas-heavy blockchain transactions can dominate the action cost

Circle Nanopayments and Arc make this type of pricing practical. The project can charge **0.001 USDC per action**, which is small enough for real-time hardware usage while still being programmable, verifiable, and repeatable.

## Possible Use Cases

The same architecture can be reused for:

- pay-per-use IoT devices
- robotic actuators
- smart locks and access gates
- vending or dispensing machines
- paid sensor reads
- electric charging or metered utilities
- autonomous agents buying physical-world actions

## Submission Assets

- Cover image: `assets/arc-esp32-nanorelay-cover.png`
- Slide deck: `submission/arc-esp32-nanorelay-slides.pdf`

## License

MIT
