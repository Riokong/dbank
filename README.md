# 🏦 dbank - Decentralized Banking Application

A full-stack decentralized banking application built on the Internet Computer Protocol (ICP) using Motoko smart contracts and vanilla JavaScript frontend.

## 🌟 Features

- **Secure Deposits & Withdrawals**: Handle financial transactions with built-in overdraft protection
- **Automatic Compound Interest**: Real-time interest calculation based on elapsed time
- **Persistent State**: Account balances and data survive network upgrades using stable variables
- **Web-Speed Performance**: Near-instant transactions on ICP blockchain
- **Decentralized Architecture**: No single point of failure, runs on distributed network

## 🛠 Tech Stack

**Backend:**
- **Motoko** - ICP-native smart contract language
- **Internet Computer Protocol (ICP)** - Blockchain platform
- **Canisters** - Smart contracts with persistent storage

**Frontend:**
- **Vanilla JavaScript** - Clean, dependency-free frontend
- **HTML5 & CSS3** - Modern web standards
- **ICP Agent** - Blockchain communication layer

## 🏗 Architecture

```
User Interface (JS) ←→ Smart Contract (Motoko) ←→ ICP Blockchain
```

- **Frontend**: Handles user interactions and UI updates
- **Backend**: Processes transactions and maintains state on blockchain
- **Communication**: Async calls through generated declarations

## 💡 Key Technical Concepts

### Smart Contract Features
- **Stable Variables**: Data persists across canister upgrades
- **Actor Model**: Distributed computing with message passing
- **Query vs Update**: Optimized read operations vs state-changing operations
- **Compound Interest**: Mathematical formula: `balance * (1.01 ^ seconds)`

### Blockchain Integration
- **Canister Deployment**: Smart contract hosted on ICP network
- **Cycles Model**: Pay-as-you-go computation costs
- **Consensus**: Automatic replication across 20+ nodes globally

## 🚀 Getting Started

### Prerequisites
- [DFX](https://docs.dfinity.org/docs/quickstart/local-development) - DFINITY SDK
- [Node.js](https://nodejs.org/) - JavaScript runtime

### Installation

1. Clone the repository:
```bash
git clone https://github.com/Riokong/dbank.git
cd dbank
```

2. Start local ICP network:
```bash
dfx start --background
```

3. Deploy the project:
```bash
dfx deploy
```

4. Open the application in your browser:
```bash
npm start
```

📄 About This Project
This is a personal learning project showcasing blockchain development skills. The code is available for educational purposes and portfolio demonstration.

🤝 Contributing
Pull requests are welcome!
If you’d like to improve styling, add features (like editing notes, pinning, or search), feel

---

**Built with ❤️ on the Internet Computer**