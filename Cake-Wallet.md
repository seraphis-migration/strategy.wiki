## What Is It

*Cake Wallet* is one of the most prominent Monero smartphone wallets. It's an open source third-party wallet; GitHub is [here](https://github.com/cake-tech/cake_wallet) with a [list of releases](https://github.com/cake-tech/cake_wallet/releases), website is [here](https://cakewallet.com/). They have their dedicated [subreddit](https://www.reddit.com/r/cakewallet/).

## Architecture

Cake Wallet is implemented with *Flutter*, Google's multiplatform app development system, using *Dart* as programming language. Thanks to this the wallet is available for iOS ([App store entry](https://apps.apple.com/us/app/cake-wallet-for-xmr-monero/id1334702542)) as well as for Android ([Play store entry](https://play.google.com/store/apps/details?id=com.cakewallet.cake_wallet&hl=en_US)) with more or less identical functionality; the iOS version was published first, whereas the Android version is a later addition.

Recently a "Monero only" version was introduced, see https://monero.com/.

It is still necessary to find out whether Cake Wallet uses `wallet2` directly or uses the "Wallet API" like e.g. the GUI wallet does. Some kind of low-level interfacing code seems to be [here](https://github.com/cake-tech/cake_wallet/blob/main/cw_monero/lib/api/wallet.dart).