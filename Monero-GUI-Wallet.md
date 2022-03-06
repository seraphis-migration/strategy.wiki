# Monero GUI Wallet

## What Is It

The *GUI wallet* is one of two "official" Monero wallets, i.e. wallets that are developed as integral part of the Monero project. Its GitHub is [here](https://github.com/monero-project/monero-gui) with a [list of releases](https://github.com/monero-project/monero-gui/releases). It's also offered for download from [getmonero.org](https://www.getmonero.org/downloads/#gui).

## Architecture

It is implemented using the [Qt framework](https://www.qt.io/), [QML](https://doc.qt.io/qt-5/qmlapplications.html), JavaScript, and some C++. It does not interface with `wallet2` directly, but through a layer called *Wallet API*. That layer is technically not part of the GUI repository, but of the Monero repository (see [here](https://github.com/monero-project/monero/tree/master/src/wallet/api)).

It supports both the Ledger and the Trezor hardware wallets.
