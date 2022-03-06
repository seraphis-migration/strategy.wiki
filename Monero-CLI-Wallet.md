## What Is It

The *CLI Wallet* is one of two "official" Monero wallets, i.e. wallets that are developed as integral part of the Monero project. It's an integral part of the Monero core software, see its [download page](https://www.getmonero.org/downloads/#cli) on the getmonero.org website.

## Architecture

It's implemented mostly in a single quite [big C++ source file](https://github.com/monero-project/monero/blob/master/src/simplewallet/simplewallet.cpp) and interfaces directly with `wallet2`. Its roots go back to the original CryptoNote codebase where the "simplewallet" was still, well, simple. Today you could call it the "reference Monero wallet implementation".

It's the only Monero wallet that fully supports multisig. It supports both the Ledger and the Trezor hardware wallets.
