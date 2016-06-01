Later we'll want to decentralize the Crowdocracy so there is no single point of control. One idea would be to use the decentralized and open blockchain to create many decentralized crowds. 

Ideally this would exist as some sort of autonomous, decentralized software like a "decentralized autonomous corporation" or DAO. That approach could work for hosting a crowd.

Could imagine DAO crowd bank that:

_Setup the bank_
1. accepts $27 from N participants, creating a $27*N bank
2. creates a public/private key pair for this crowd and a majority vote threshold (say M=51%)
3. distributes the private key among N participants via Shamir's Secret Sharing

_Initialize voting blockchain_
The DAO is running the Voting module ([ticket](https://github.com/rdixit/crowdocracy/issues/1)) and faithfully recording every bill, comment and vote into a blockchain

_Automatically disburse approved budgets_
1. The DAO accepts secrets from users as a proxy for their "vote" on a bill. 
2. When it receives M% the DAO can recreate the bank's private key
3. The DAO signs the bill, creating a hash of the decision to be inserted in the blockchain
4. Securely forget the private key and secrets
5. Disburse funds 

_Connect with other DAO micro banks_
Many DAO micro banks might co-operate on funding joint endeavors. Both DAO's would propose separate bills in their own blockchain although not sure how they'd be linked (maybe just include both bill hashes?)







**Resources**
- [Opensource DAO code running on Etherium](https://github.com/slockit/DAO)
- [Background, Popular press article on DAO's](https://backchannel.com/can-an-arcane-crypto-ledger-replace-uber-spotify-and-airbnb-f8ce3846d84a#.6afad5x9l)
- [Background, decentralized Reddit + bitcoin proposal](https://ryanxcharlestimes.com/fix-reddit-with-bitcoin-7da3f85fb9ba#.8bmvxa73s)