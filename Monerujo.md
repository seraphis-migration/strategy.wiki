# Monerujo

## What Is It

*Monerujo* is one of the most prominent Monero smartphone wallets. Its website is [here](https://www.monerujo.io/), its GitHub [here](https://github.com/m2049r/xmrwallet) with a [list of releases](https://github.com/m2049r/xmrwallet/releases). They also have their dedicated [subreddit](https://www.reddit.com/r/Monerujo/). It's available for download on the Play Store [here](https://play.google.com/store/apps/details?id=com.m2049r.xmrwallet&hl=en&gl=US).

## Architecture

Currently Monerujo is available only for Android. Recently however funding completed for building a PoC for an iOS version, see e.g. on their [funding page](https://funding.monerujo.app/).

The Android version is written in Java. It supports view-only wallets. It supports the [Ledger hardware wallet](https://anhdres.medium.com/how-to-use-monerujo-with-the-ledger-nano-s-758fff199bb4), but not the Trezor hardware wallet as it seems.

Internally the code does not use `wallet2` directly, but through the same "Wallet API" that the GUI wallet uses (see [here](https://github.com/m2049r/xmrwallet/blob/master/external-libs/include/wallet2_api.h)).

