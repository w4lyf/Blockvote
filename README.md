<img width="1920" height="1080" alt="4 5 1 HomePage" src="https://github.com/user-attachments/assets/bf0236b5-4267-4acc-99b7-01bbb295ded9" /># Blockchain-Based-Voting-System

# Block Vote — Decentralized Voting System

A secure, transparent voting web application that integrates a React frontend, Node/Express backend, and Ethereum smart contracts. This README explains how to set up, run, test, and deploy the project.

Repository links

* Root package: [package.json](package.json) (see [`scripts`](package.json) such as [`scripts.start`](package.json), [`scripts.dev`](package.json), [`scripts.install-all`](package.json))
* Server entrypoint: [server/index.js](server/index.js)
* Server helpers / docs: [server/ganache-setup.md](server/ganache-setup.md)
* Smart contract config: [contracts/truffle-config.js](contracts/truffle-config.js)
* Deployment guide: [DEPLOYMENT\_GUIDE.md](DEPLOYMENT_GUIDE.md)
* Compiled contract artifact: [server/VotingSystem.json](server/VotingSystem.json)
* Client app: [client](client/) (React app)

Contents

* Overview
* Prerequisites
* Setup (install \& env)
* Local development (server + client)
* Smart contracts (Ganache, Truffle, deployment)
* MetaMask configuration
* Building \& Production
* Deployment options \& links
* Troubleshooting

\---

Overview

* Frontend: React + Chakra UI ([client](client/))
* Backend: Node.js + Express + SQLite (or production PostgreSQL) ([server/index.js](server/index.js))
* Smart contracts: Truffle-based contracts in [contracts](contracts/)
* Authentication: JWT, bcrypt
* OTP email verification via Gmail (nodemailer)

Prerequisites

* Node.js v14+ (recommend v16 or v18)
* npm (or yarn)
* Truffle (for contract deployment): `npm install -g truffle`
* Ganache CLI or Ganache GUI (for local blockchain): see [server/ganache-setup.md](server/ganache-setup.md)
* MetaMask browser extension

Quick setup (local)

1. Clone the repo and open it:
git clone <repo-url>
cd block-vote
2. Install dependencies

   * Install root dependencies and client/server:
npm run install-all
   * Or manually:
npm install
cd client \&\& npm install
cd ../server \&\& npm install
3. Environment variables

   * Create a `.env` in `server/` (see below). Example:
PORT=5000
NODE\_ENV=development
EMAIL\_USER=your-gmail@gmail.com
EMAIL\_PASS=your-app-specific-password
JWT\_SECRET=your-secret-key-min-32-chars
ETHEREUM\_NODE\_URL=http://127.0.0.1:7545
CONTRACT\_ADDRESS=<deployed\_contract\_address>
ADMIN\_ETHEREUM\_ADDRESS=<ganache\_admin\_address>
CHAIN\_ID=1337
   * Frontend environment (for local dev you can use `client/.env`):
REACT\_APP\_API\_URL=http://localhost:5000
REACT\_APP\_NETWORK\_ID=1337
REACT\_APP\_NETWORK\_NAME=Local Ganache
REACT\_APP\_RPC\_URL=http://127.0.0.1:7545

   Files referenced in this repo:

   * server main: [server/index.js](server/index.js)
   * contract config: [contracts/truffle-config.js](contracts/truffle-config.js)
   * ganache guide: [server/ganache-setup.md](server/ganache-setup.md)
   * full deployment instructions: [DEPLOYMENT\_GUIDE.md](DEPLOYMENT_GUIDE.md)

   Local development (run app)

1. Start Ganache (see below) or ensure `ETHEREUM\_NODE\_URL` points to your node.
2. Start both server and client concurrently (recommended):
npm run dev

   * This runs the server (nodemon) and client (React dev server). See [`scripts.dev`](package.json).
3. Alternatively run individually:

   # start server

   cd server
npm start

   # in another terminal start client

   cd client
npm start

4. Open browser:

   * Frontend: http://localhost:3000
   * API: http://localhost:5000 (default; matches `PORT` in `.env`)

   Smart contracts (Ganache \& Truffle)

* Quick Ganache setup:

  * CLI:
ganache-cli -p 7545 -i 1337 --accounts 10 --defaultBalanceEther 100
  * Or use Ganache GUI and set RPC server to `http://127.0.0.1:7545`, Network ID `1337`.
  * See full instructions and verification commands in [server/ganache-setup.md](server/ganache-setup.md).
* Deploy contracts locally:
cd contracts
truffle migrate --reset --network development

  * The Truffle network config lives in [contracts/truffle-config.js](contracts/truffle-config.js).
  * After deployment, copy the deployed contract address into `server/.env` as `CONTRACT\_ADDRESS`. Also update `ADMIN\_ETHEREUM\_ADDRESS`.
* Artifacts:

  * Compiled contract JSON for server usage: [server/VotingSystem.json](server/VotingSystem.json)

  MetaMask setup

1. Install MetaMask browser extension.
2. Create or import an account.
3. Add a custom RPC network for Ganache:

   * RPC URL: http://127.0.0.1:7545
   * Chain ID: 1337
   * Network name: Ganache Local
4. Import an account private key from Ganache (the private key printed by Ganache) into MetaMask for testing.
5. Ensure the wallet address matches `ADMIN\_ETHEREUM\_ADDRESS` in `server/.env` where needed.

   Building for production

1. Build frontend:
cd client
npm run build

   * The built files will be in `client/build/`.
2. Serve static frontend from server:

   * The repo's [DEPLOYMENT\_GUIDE.md](DEPLOYMENT_GUIDE.md) includes an example to update [server/index.js](server/index.js) to serve `client/build` when `NODE\_ENV === 'production'`.
3. Run server (production):
NODE\_ENV=production PORT=8080 node server/index.js

   * Or use process managers (pm2) or containerize (see below).

   Deployment options

* Short list (full steps in [DEPLOYMENT\_GUIDE.md](DEPLOYMENT_GUIDE.md)):

  * Frontend: Vercel or Netlify (deploy `client/`)
  * Backend: Railway, Render, or Heroku (set root to `server/` for Railway)
  * All-in-one: Railway using a monorepo Dockerfile (see [DEPLOYMENT\_GUIDE.md](DEPLOYMENT_GUIDE.md))
  * Database: SQLite is included. For production use PostgreSQL — the guide gives sample `server/config/database.js` adjustment.

  Sample .env (server/.env.production)
PORT=8080
NODE\_ENV=production
DATABASE\_URL=postgres://username:password@host:5432/database
EMAIL\_USER=your-gmail@gmail.com
EMAIL\_PASS=your-app-specific-password
JWT\_SECRET=your-super-secret-jwt-key-min-32-chars
CORS\_ORIGIN=https://your-frontend-url.vercel.app

  Useful scripts (from [package.json](package.json))

* npm start — run server (`node server/index.js`)
* npm run client — start frontend dev server
* npm run server — start backend with nodemon
* npm run dev — run client \& server concurrently
* npm run install-all — install root, client, and server deps
* npm run build — builds frontend: `cd client \&\& npm run build`

  Troubleshooting \& tips

* CORS errors: confirm `CORS\_ORIGIN` in server env.
* DB connection: ensure `DATABASE\_URL` is valid for PostgreSQL; SQLite file included for local testing.
* MetaMask network mismatch: set chain id / RPC as in Ganache or testnet RPC.
* Email (OTP) not sending: verify Gmail app password and `EMAIL\_USER`/`EMAIL\_PASS`.
* Contract issues: re-run `truffle migrate --reset` and update contract address in `server/.env`.

  Where to read more in this repo

* Project deployment walkthrough: [DEPLOYMENT\_GUIDE.md](DEPLOYMENT_GUIDE.md)
* Ganache local blockchain: [server/ganache-setup.md](server/ganache-setup.md)
* Contract network settings: [contracts/truffle-config.js](contracts/truffle-config.js)
* Server startup: [server/index.js](server/index.js)


