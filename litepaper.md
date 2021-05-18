## the finalized scope of problem we will solve in phrase 1

You can directly read them on https://dweb-search.on.fleek.co/ too.

### Definition
A decentralized Search Engine for IPFS and Filecoin.

### Motivations and the problems we are solving
- A lot of webpage/datasets on ipfs&filecoin lack the metadata, it is not easy to searchd and used.
- A open and decentralized web is needed by more and more people, so a search engine support web3 rss and web3 Creative Commons licence and other standards is needed because of better decentralized features and incentive mechanism.
- The reward of creators and curators are controlled by the big platform. 
- Many creators are not fimilar with new technology such IPFS, they need someone help them solve these problem.

## Technical selection
- We use python and mongodb as backend. We use tornado(a asynchronous web framework) and motorengine/motor as the asynchronous database driver.
- Code is open-sourced and all the metadatas are exported as jsonl file so that everyone can use them to build a dweb-search-engine again.
- We use and extend https://jsonfeed.org/ specification in API, so every search API is a valid json-feed(silimar to RSS) with licence and  wallet info.
- We use frontend which can be hosted on IPFS, so everyone can assess them easily. And other develops can design and write their own frontend UX.
- We use tags and titles to search data in mongodb, elasticSearch will be supported too.


## Prototype and a Minimum Viable Product
- The alpha v0.2.0 version of the MVP/demo is here:  https://dweb-search.on.fleek.co/
- Code is here: https://github.com/anwen/dweb-searcher/

## Service implementation
- A simple and full implementation of the Service is done. But more features will be added.
- Anyone insert/query the meta information. (we don't offer the comment api)   If anyone want to comment about the metadata, they can use: https://github.com/anwen/dweb-search/discussions .
- The incentive APIs is implemented. People can add wallets in the metadata, we support Filecoin-qrcode, likecoin-web2, the API which wikipedia is using.  We will support more APIs in the future.


