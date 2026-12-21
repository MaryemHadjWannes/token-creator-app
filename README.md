# Token Creator App

A small web app to create your own token without writing Solidity: fill in a form, and the server deploys an **ERC-20** token or an **ERC-721** NFT for you and returns the contract address.

Built with **Express**, **web3.js** and **OpenZeppelin** contracts.

## How it works

![Token Creator: fill a form, get a contract](docs/diagrams/flow.svg)

1. **The browser** shows two forms: name, symbol and supply for an ERC-20, or a token URI for an ERC-721.
2. **The Express server** receives the form as JSON on `POST /create-erc20` or `POST /create-erc721`.
3. **The controller** takes the first account of the Ethereum node, estimates the gas, then deploys the contract (and mints token #0 with your URI for the ERC-721).
4. **The contract address** comes back to the browser.

The browser never holds a private key: the deploying account belongs to the node the server connects to (`INFURA_URL`), and that account pays the gas and owns the tokens.

## Contracts

| Contract | Based on | What it does |
| --- | --- | --- |
| `CustomERC20` | OpenZeppelin `ERC20` | Your name and symbol; the initial supply is minted to the deployer |
| `CustomERC721` | OpenZeppelin `ERC721URIStorage` | Mints NFTs with a metadata URI |

## Getting started

```bash
git clone https://github.com/MaryemHadjWannes/token-creator-app.git
cd token-creator-app
npm install
```

Create a `.env` file:

```bash
PORT=3000
INFURA_URL=http://127.0.0.1:8545   # a local node (Ganache) or a testnet endpoint
```

Compile `contracts/ERC20.sol` and `contracts/ERC721.sol` and save their ABI and bytecode as `src/ERC20.json` and `src/ERC721.json` (the controller loads them from there), then start the server:

```bash
node src/app.js
```

Open http://localhost:3000.

> Use a local chain or a testnet. Never put a real wallet behind this server.

## Status

Work in progress. Before the app runs end to end:

- the form script at the end of `src/app.js` belongs in `public/app.js` (the page loads `/app.js`);
- the compiled `src/ERC20.json` and `src/ERC721.json` are not in the repo yet.

## Project structure

```
contracts/          ERC20.sol, ERC721.sol (OpenZeppelin v5)
public/             index.html, style.css: the two forms
src/app.js          Express server and routes
src/tokenController.js   deploys the contracts with web3.js
docs/diagrams/      the diagram above
```

## Author

[Maryem Hadj Wannes](https://github.com/MaryemHadjWannes)
