## What Is It

*MyMonero* is probably the oldest third-party Monero wallet. It's available in a large number of different versions, see below. Its website is [here](https://mymonero.com/), its collection of GitHub repositories [here](https://github.com/mymonero), its dedicated subreddit [here](https://www.reddit.com/r/MyMonero/).

## Architecture

Unlike most other Monero wallets MyMonero apps do not scan the Monero blockchain themselves by fetching blocks directly from Monero daemons using the Monero core `wallet2` class, but they work together with a special backend that does the scanning for them, using the view private key.

The oldest member of the "family" is the [web wallet](https://wallet.mymonero.com/) that runs fully client-side in the browser. It's JavaScript code (and some WASM code?) that was written by hand in part and compiled/transpiled to JavaScript (and WASM?) from the Monero core C++ code in part by using [Emscripten](https://emscripten.org/) (see [this repository](https://github.com/mymonero/mymonero-core-js)).

The [desktop wallet](https://github.com/mymonero/mymonero-app-js) is built on [Electron](https://www.electronjs.org/).

It's still to be found out what is the exact architecture of the [iOS smartphone app](https://github.com/mymonero/mymonero-app-ios) and the [Android smartphone app](https://github.com/mymonero/mymonero-app-ios), but a first glance shows again heavy use of JavaScript and of course of the scanning backend.

From a technological point of view the web wallet might well be the most "unusual" Monero wallet in existence. Migrating the MyMonero wallets to Seraphis and Jamtis might bring unique and especially hard challenges.