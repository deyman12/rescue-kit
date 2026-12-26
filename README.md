# Rescue Kit

Five Bitcoin self-rescue tools, framed by the problem they solve. Each tool runs offline, on your own machine, on your own wallet only. Live page: https://deyman12.github.io/rescue-kit/

## The five tools

- **seed-rescue**: recover a BIP39 mnemonic with a missing or mistyped word. https://github.com/deyman12/seed-rescue
- **wallet-dat-auditor**: check whether a wallet.dat file carries the known fake-file marker. https://github.com/deyman12/wallet-dat-auditor
- **coldcard-entropy-auditor**: audit a seed against the vulnerable Coldcard firmware entropy model. https://github.com/deyman12/coldcard-entropy-auditor
- **psbt-inspector**: read a PSBT before you sign it. https://github.com/deyman12/psbt-inspector
- **brainwallet-auditor**: audit a brainwallet passphrase. https://github.com/deyman12/brainwallet-auditor

## Install

Each tool installs from its own git repository, for example:

```
pip install git+https://github.com/deyman12/seed-rescue.git
```

Or get all five plus 57 more in one window: [crypto-tools-gui v1.1.3](https://github.com/deyman12/crypto-tools-gui/releases/tag/v1.1.3), with executables for Linux, Windows, and macOS.

## Notes

- Never paste a seed phrase into a website. These tools run locally.
- Not finding the fake-file marker in a wallet.dat proves nothing on its own.
- The Coldcard entropy figures are vendor estimates, not independently established for every device.
