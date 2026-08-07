# 🗳️ Decentralized Voting DApp

A decentralized voting application built using **Solidity**, **React (Vite)**, **Hardhat**, **Ethers.js**, and **MetaMask**. The application provides a secure, transparent, and tamper-resistant voting system on the Ethereum blockchain, enabling administrators to manage elections and users to cast votes securely.

---

## 🚀 Features

- Secure blockchain-based voting
- One smart contract per election
- Candidate registration and management
- Secure voter registration
- One vote per registered voter
- Transparent vote counting
- MetaMask wallet integration
- Ethereum Sepolia Testnet deployment

---

## 🛠️ Tech Stack

### Blockchain
- Solidity
- Ethereum Sepolia Testnet
- Hardhat
- Ethers.js

### Frontend
- React
- Vite
- JavaScript
- CSS

### Wallet
- MetaMask

### Development Tools
- Git
- GitHub
- Alchemy
- Vercel

---

## 📁 Project Structure

```text
decentralized-voting-dapp
│
├── contracts_backend
│   ├── contracts
│   │   └── VotingElection.sol
│   ├── scripts
│   │   └── deploy.js
│   ├── hardhat.config.js
│   └── package.json
│
├── voting_dapp_frontend
│   ├── src
│   ├── public
│   ├── package.json
│   └── vite.config.js
│
└── README.md
```

---

## ⚙️ Installation

### Clone the Repository

```bash
git clone https://github.com/AmlanPandey/decentralized-voting-dapp.git
cd decentralized-voting-dapp
```

### Install Backend Dependencies

```bash
cd contracts_backend
npm install
```

### Install Frontend Dependencies

```bash
cd ../voting_dapp_frontend
npm install
```

---

## 🚀 Deploy Smart Contract

Configure your `.env` file inside `contracts_backend`:

```env
SEPOLIA_RPC_URL=YOUR_SEPOLIA_RPC_URL
PRIVATE_KEY=YOUR_WALLET_PRIVATE_KEY
```

Deploy the contract:

```bash
npx hardhat run scripts/deploy.js --network sepolia
```

After deployment, copy the generated contract address.

---

## ⚙️ Configure Frontend

Update the deployed contract address in:

```javascript
config.js

export const CONTRACT_ADDRESS = "YOUR_DEPLOYED_CONTRACT_ADDRESS";
```

---

## ▶️ Run the Application

```bash
cd voting_dapp_frontend
npm run dev
```

Open the application in your browser and connect your MetaMask wallet.

---

## 🔒 Smart Contract Features

- Election creation
- Candidate management
- Voter registration
- Secure vote casting
- Election status management
- Result declaration
- Immutable vote records

---

## 🛡️ Security Features

- Wallet-based authentication using MetaMask
- Admin-controlled election management
- One vote per registered voter
- On-chain vote storage
- Immutable blockchain records
- Transparent vote verification

---

## 🔮 Future Enhancements

- Multi-election dashboard
- Election analytics
- Mobile responsive interface
- IPFS integration
- Smart contract verification on Etherscan
- Role-based access management
