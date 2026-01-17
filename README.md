# 🚀 Avalanche Full Stack dApp – Day 5

## 📌 Overview
Project ini merupakan hasil penyelesaian **Day 5 Avalanche Indonesia Short Course**, dengan fokus pada integrasi dan deployment full stack dApp berbasis blockchain Avalanche.

Aplikasi ini menghubungkan:
- Smart Contract (on-chain)
- Backend API (off-chain, read-only)
- Frontend Web (user interaction)

Semua layer terintegrasi dan berjalan end-to-end di environment production.

---

## 🧠 Arsitektur Aplikasi
- **Smart Contract:** Solidity + Hardhat  
  Menyimpan state dan logic utama di blockchain
- **Backend:** NestJS + viem  
  Menyediakan API untuk membaca data blockchain
- **Frontend:** Next.js  
  Menangani UI, wallet connection, dan transaksi
- **Blockchain:** Avalanche Fuji Testnet  

📌 Backend tidak menyimpan private key dan tidak mengirim transaksi.

---

## 🔁 Flow Aplikasi
**Read Flow**  
Frontend → Backend API → Blockchain  

**Write Flow**  
Frontend → Wallet → Blockchain  

Backend hanya berperan sebagai layer pembaca data (read-only).

---

## ⚙️ Environment Configuration
Konfigurasi environment dipisahkan menggunakan `.env`:

### Frontend
```env
NEXT_PUBLIC_BACKEND_URL=https://simple-dapp-avalanche.up.railway.app

*Backend*
RPC_URL=https://api.avax-test.network/ext/bc/C/rpc
CONTRACT_ADDRESS=0x...
"Submission of Homework Day 5"
Link deployment smart contract:
https://testnet.snowtrace.io/address/0x...

Link deployment backend:
https://simple-dapp-backend.up.railway.app

Link deployment frontend:
https://simple-dapp-avalanche.vercel.app

