Welcome to the unionledger wiki!
# 🪙 Wallet Verification & RPC Fallback

UnionLedger uses Ethereum RPC endpoints to verify contributor wallets securely and auditably.

## ✅ Supported Networks
- Ethereum Mainnet
- Sepolia Testnet
- Holesky Testnet

## 🔐 Verification Flow
1. Contributor enters wallet address during onboarding.
2. System checks balance via fallback RPC logic.
3. Alerts triggered if verification fails or balance is zero.

## 🧩 Fallback Logic
Rotates across multiple RPC endpoints:
- `https://rpc.ankr.com/eth`
- `https://rpc.ankr.com/eth_sepolia`
- `https://rpc.ankr.com/eth_holesky`

## 📡 Slack Alerts
Failed verifications trigger alerts in the audit channel:
