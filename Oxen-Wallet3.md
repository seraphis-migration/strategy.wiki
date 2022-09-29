[Oxen](https://oxen.io/), originally called *Loki*, is a code fork of Monero about 4 years old, as can be seen on their [GitHub](https://github.com/oxen-io/oxen-core). As a fork, they still use [wallet2](https://github.com/oxen-io/oxen-core/blob/dev/src/wallet/wallet2.cpp), although with quite a number of modifications of course.

As reported e.g. [here](https://oxen.io/blog/weekly-oxen-labs-update-190) in their weekly dev updates, a complete wallet rewrite is under way for quite some time already, under a project name of *wallet3*, that will fully replace the inherited Monero wallet. Details about ongoing work can be seen on GitHub e.g. [here](https://github.com/oxen-io/oxen-core/pull/1490) and [here](https://github.com/oxen-io/oxen-core/pull/1477). The lead dev [tewinget](https://github.com/tewinget) worked on Monero before they moved on to Loki.

It seems it will use SQLite to manage the wallet cache, see the [DB schema](https://github.com/tewinget/oxen-core/blob/wallet3/src/wallet3/db_schema.cpp). [This](https://github.com/tewinget/oxen-core/blob/wallet3/src/wallet3/rpc/commands.h) seems to define the RPC commands.

Info about what triggered this full rewrite and what its primary goals are could not be found.

------

Update: In the meantime this wallet update was merged into the *dev* branch of the Oxen GitHub repository. You can see the code [here](https://github.com/oxen-io/oxen-core/tree/dev/src/wallet3). This might give some ideas how to structure the Seraphis wallet.