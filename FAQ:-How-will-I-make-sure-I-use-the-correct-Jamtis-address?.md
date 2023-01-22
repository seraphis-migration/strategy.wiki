Jamtis addresses are [nearly 200 characters long](https://github.com/seraphis-migration/strategy/wiki/FAQ:-Why-are-Jamtis-addresses-so-long,-with-nearly-200-characters%3F). This makes it quite hard to make sure you use the Jamtis address you want to use by checking it visually, or in other words to see whether two Jamtis addresses are identical, even more so as wallet apps will probably only show full addresses on demand because of limited screen space.

The proposed solution to this problem is called *recipient identifier*, abbreviated as *RID*. An RID consists of 25 alphanumeric characters derived from a full address that are separated by underscores for better readability and looks like this: `regne_hwbna_u21gh_b54n0_8x36q`. Instead of comparing the address, users can compare the much shorter RID. (See also [this chapter](https://gist.github.com/tevador/50160d160d24cfc6c52ae02eb3d17024#211-recipient-ids) in the Jamtis "spec".)

While several addresses can have an identical RID, the chances to hit on such a case are very slim. In any case, comparing RIDs should be much safer than just comparing the first and the last N characters of an address like it's often done nowadays with 95-character Monero addresses.

An RID is not a replacement for the full address; you can't send XMR to an RID.
