# KEMET public brand assets

Official icon files and draft metadata templates for the KEMET token (KemetForge). This repository holds artwork and templates only. It contains no contract source, deployment tooling, keys or internal review material.

**Status: no KEMET token has been deployed.** Every address in `metadata/` is `null` and the token list is intentionally invalid until a reviewed release fills it. Do not treat any contract as KEMET because of its name or symbol. Official addresses will be published together on kemetforge.com, the block explorers and this repository.

## Icon files (`kemet/`)
|File|Size|Use|
|---|---|---|
|`logo.png`|256×256 PNG|Default icon for wallets and token lists|
|`logo.svg`|vector, 1024 viewBox|Simplified flat version (Etherscan family, Superchain list)|
|`logo-32.png`, `logo-64.png`, `logo-128.png`|small sizes|Wallet lists, explorers (64 px PNG)|
|`logo-512.png`, `logo-1024.png`|large sizes|Listing sites, print|

Verify files with `cd kemet && sha256sum -c SHA256SUMS`. Link icons by a full commit SHA, not by branch, so the bytes cannot change under you:
`https://raw.githubusercontent.com/Lord1Egypt/kemet-assets/<full-commit-sha>/kemet/logo.png`

Published files are never replaced in place. A new version gets a new file name.

## Metadata templates (`metadata/`)
- `token.json`: name, symbol, decimals (18), global maximum supply (21,000,000), canonical chain (Ethereum).
- `list.draft.json`: Uniswap-schema token list draft for Ethereum (1), Polygon PoS (137) and Base (8453), linked with `bridgeInfo`.
- `trustwallet/`, `superchain/`, `explorers/`: per-platform templates.

## Rights
The KEMET Ankh artwork is © KemetForge, all rights reserved. Wallets, explorers, token lists and listing sites may display these files unmodified to identify the KEMET token. Any other use needs written permission. Trademark clearance is pending.
