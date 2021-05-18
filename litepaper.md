## The finalized scope of problems we will solve in phase 1

You can directly read them on https://dweb-search.on.fleek.co/ too.


### Motivations and the problems we are solving
- A lot of webpage/datasets on ipfs&filecoin lack metadata, thus it's not easy for them to be searched and used.
- An open and decentralized web is in need for more and more people, so we need to design a search engine that supports web3 rss and web3 Creative Commons licence and other standards which has better decentralized features and incentive mechanism.
- The reward of creators and curators are controlled by big companies at present which is not good. 
- Many creators are not familiar with new technology such IPFS, so they need someone to help them solve these problems.


### Our product
A decentralized Search Engine for IPFS and Filecoin.



## Technical selection
- We use python and mongodb as backend. We use tornado(a asynchronous web framework) and motorengine/motor as the asynchronous database driver.
- Code is open-sourced and all the metadatas are exported as jsonl file so that everyone can use them to build a dweb-search-engine again.
- We use and extend https://jsonfeed.org/ specification in API, so every search API is a valid json-feed(silimar to RSS) with licence and  wallet info.
- We use independent front-end codebase which can be hosted on IPFS, so everyone can access them easily. And other developers can design and write their own frontend UI.
- We use tags and titles to search data in mongodb, and ElasticSearch will be supported too.


## Prototype and a Minimum Viable Product
- The alpha v0.2.0 version of the MVP/demo is here:  https://dweb-search.on.fleek.co/
- Code is here: https://github.com/anwen/dweb-searcher/

## Service implementation
- Full implementation of the Service is done. More extra features will be added later.
- Anyone can insert/query the meta information. (we won't offer the comment api)   If anyone wants to comment about the metadata, they can use: https://github.com/anwen/dweb-search/discussions .
- The incentive APIs are implemented. Users can add wallets in the metadata. Now we support Filecoin-qrcode, likecoin-web2 and the API that wikipedia is using.  We will support more APIs in the future.


