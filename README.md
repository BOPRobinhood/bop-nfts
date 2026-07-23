# BOP Reward NFTs

Collection assets for **Board of Proof** on Robinhood Chain: **500** membership NFTs (**Proof #001** … **Proof #500**).

| Repo | Role |
|------|------|
| [board-of-proof](https://github.com/BOPRobinhood/board-of-proof) | Website + API |
| [bop-contracts](https://github.com/BOPRobinhood/bop-contracts) | Solidity (`BopRewardNft`, vault, attestations) |
| **This repo (`bop-nfts`)** | Gallery PNGs + on-chain metadata JSON |

Swap rate on-chain: **400,000 $BOP ↔ 1 NFT** (reversible). Site: [bop-rh.xyz](https://bop-rh.xyz).

## Layout

```text
1.png … 500.png     Website / API gallery art
metadata/
  1.json … 500.json On-chain tokenURI metadata (IPFS image links)
```

## Website gallery

PNGs are numbered **without** zero-padding: `1.png`, `2.png`, … `500.png`.

The API serves them at:

```text
https://api.bop-rh.xyz/images/nfts/{id}.png
```

On the API host, this repo is cloned to `/opt/bop/public/images/nfts`. The Netlify site loads those URLs (not from the app repo).

## On-chain metadata

Each `metadata/{id}.json` looks like:

```json
{
  "name": "Proof #001",
  "subtitle": "1 of 500 BOP",
  "description": "BOP: Just a board of proof on Robinhood Chain.",
  "image": "ipfs://bafybeifopwtgxwopuxbwdwiqjddvnzaq6qhmgdru4k5fjvlzracujc6zxe/1.png"
}
```

IPFS image folder CID: `bafybeifopwtgxwopuxbwdwiqjddvnzaq6qhmgdru4k5fjvlzracujc6zxe`  
`tokenURI(n)` on the NFT contract points at the metadata base + `{n}.json`.

## Art notes

- Prefer square PNGs (512×512 or 1024×1024).
- Keep files small enough for fast gallery loads on Dividend Claims.
