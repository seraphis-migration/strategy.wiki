There is a server that can manage Monero wallets that is part of the core Monero software distribution in the form of the `monero-wallet-rpc` binary.

It uses [JSON RPC](https://en.wikipedia.org/wiki/JSON-RPC) for communication between clients and server. For the commands see e.g. [the documentation](https://www.getmonero.org/resources/developer-guides/wallet-rpc.html) on the getmonero.org website. The ultimate reference is this [header file](https://github.com/monero-project/monero/blob/master/src/wallet/wallet_rpc_server_commands_defs.h) in the Monero source because that's sure to be fully up-to-date which is not necessarily true for other documentations.

The [Monero Ecosystem](https://github.com/monero-ecosystem) GitHub offers a number of libraries in various programming languages that facilitate using the RPC server.

It has a number of limitations; e.g. you can only work with 1 wallet at a time. There are no callbacks; to wait for something you have to make repeated calls.

Still, you can see the set of these RPC commands as a second "official" Monero wallet API, beside `wallet2.h`, and it's fairly feature-complete.
