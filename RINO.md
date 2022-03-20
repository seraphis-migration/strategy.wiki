[RINO](https://test.rino.io/) ([announcement](https://www.reddit.com/r/Monero/comments/t5nz6y/announcing_rino_stagenet_testers_wanted/) on Reddit, [Twitter](https://twitter.com/RINOwallet)) is a new Monero web wallet currently in public beta. It's quite unique as it uses 2/3 multisig to achieve security, see [their FAQ](https://test.rino.io/faq#multisig) about this.

The wallet itself is open source ([GitHub](https://github.com/rino-wallet)), and they plan to offer reproducible builds so people can check that what is running in their browser is exactly the published code of the wallet.

It uses @woodser 's [monero-cpp](Woodser's-API-Specification) and *monero-javascript* libraries, and parts of the core Monero code base compiled to WASM for running it in the browser.