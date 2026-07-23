# NFT showcase art

Drop collection images here for the Dividend Claims **The Collection** grid.

## Naming

Files are numbered without zero-padding:

```text
1.png
2.png
…
500.png
```

Wired in `src/data/nftCollection.ts` as `/images/nfts/{id}.png`.

## Tips

- Square art (e.g. 512×512 or 1024×1024) looks best in the grid.
- WebP/PNG/JPG all work; keep files reasonably small for the homepage load.
- On-chain mint metadata lives in `metadata/` (`1.json`…`500.json`), pointing at IPFS images under CID `bafybeifopwtgxwopuxbwdwiqjddvnzaq6qhmgdru4k5fjvlzracujc6zxe`.
- This folder’s PNGs are for the website gallery (`/images/nfts/{id}.png`).
