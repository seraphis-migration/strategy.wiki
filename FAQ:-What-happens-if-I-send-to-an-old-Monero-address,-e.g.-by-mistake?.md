You won't be able to. That mistake can't happen.

Seraphis wallet apps will only accept new Jamtis-style addresses and reject any "old" 95-character Monero addresses.

If continue to use an old wallet app after the Seraphis hardfork it will of course continue to accept old addresses as it ever did, but the resulting transaction won't execute: A Monero daemon running on Seraphis will reject the transaction as invalid, and an "old" / pre-hardfork Monero daemon will be cut off from the network which will likewise prevent the transaction from going through.

### More Info

In the unlikely event that the Seraphis hardfork leads to a [chain split](https://github.com/seraphis-migration/strategy/wiki/FAQ:-Will-Seraphis-result-in-a-chain-split,-with-Monero-%22old%22-and-Monero-%22new%22%3F) and the "old" Monero network lives on, it would of course be possible to send your transaction with a pre-Seraphis wallet and daemon, using old Monero addresses, but you won't be able to send any funds to somebody on the new Seraphis based network, and the funds won't reach the wallet that once had the corresponding old address.
