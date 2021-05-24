One month ago, before I start developing Dweb Search(a dweb search engine for IPFS&filecoin), I did some research about this subject. I browsed through a lot of online information, and took some deep thought, and I also surveyed in a wide range of aspects. But I didn't write them down then. Below is a summary of those works still in my memory. I'll start with some questions. 

## How to store the metadata of datasets and creative works?
- Firstly, I think we should store metadata with the data itself, make it a self-describing file. But sometimes we didn't do that. What a pity. People didn't write all the metadata in their html/zip/jpg... Sometimes the title info is not in the data too. I like semantic web(the original meaning of web3.0), but people are lazy and lack incentive mechanisms, life is short. Should we use json-ld&ipld as metadata, or just a json file?
- 2, the world is changing, so is the metadata of data. How should we store them dynamically? For IPFS, we can store a json in the dir and use IPNS and write the IPNS-hash in the json too. What about the filecoin? There is a `Label` field in the deal-msg, some write IPFS-hash, some store a json in it.  There is slingshot project. But people write their docs and file-split&merge-method without a standard. Writing the metadata in filecoin-chain is an idea. But maybe we will wait for a long time.  I used to discuss this problem with protocol lab [in slack](https://filecoinproject.slack.com/archives/G01KU7G441Y/p1614703834402600), but it seems there is a misunderstanding of the meaning of metadata.   I also talked with the [ISCN](https://iscn.io/) team, they plan to store the metadata as ipld in likecoin-chain(based on cosmos-sdk), I will try it too.  The tmp solution is a traditional db and offers the db dump as jsonl (similar to Wikipedia do). 
- 3, I'm also observing what is happening about  NFT.  https://nft.storage/ still use eth to store title as basic metadata.  
- 4, a consistent source of funding?  https://rarible.medium.com/meet-metadata-guardians-trying-to-make-your-nft-collection-available-100-years-from-now-60a18baeed6c  `One option suggested by Sam Williams, CEO of Arweave, is to create a protocol that generates interest. That interest, he argues, will help to pay for storage costs and incentivize other users to help preserve the metadata.` This is similar with my idea.   One of my protocol is that: open source&data search engines add payment/donate-address of the data/works, if people pay or donate (this info can be write in chains too), the search engine can add it as a factor of the data score/ranking. And the owner may donate some tokens to the search engine.  Will it consistent?

## What is Dweb? Why Dweb matters? Will it succeed?
- [Introducing the Dweb](ipfs://bafybeifz3n2rkicfh5dfrz7rcm2yfirztu6jgjjpgqrohckw7qsfmdriyi/) (I pin add this webpage to IPFS)
- The IPFS/filecoin search engine can be a product of a web2.0 company. But it's not cool(no explanation) for me and the world.   
- There are many similar words related to dweb. Such as [web3](https://blockchainhub.net/web3-decentralized-web/), [indieweb](https://indieweb.org/), [getdweb](https://getdweb.net/), [redecentralize](https://redecentralize.org/), 
- For me, dweb = semantic web + openweb(clear licence) + web3(defi+DAO) + many decentralized technology&protocols + AI-with-open-data-and-source.
- I am not sure if it will succeed, but I think it worth trying. At least, we have more and more Dweb tools/protocols and genius. I

## What needs to be considered when creating a Dweb search engine
- open-source and open data so any can fork&cooperate easily. (Made the first step already)
- more data/links in IPFS/filecoin. (I am keeping collecting IPFS resources, I am focusing on arxiv-ipfs, blogs-to-ipfs, and filecoin-metadata)
- a clear spec of metadata(I will write it in detail). we extend [json-feed](https://jsonfeed.org/), we have `license` `wallet` field now.
- new protocols such web3 RSS we are developing.
- a strong community of creators and curators. (I'm building one.)

## What are the data licenses and their difference with NFT?
- If you add metadata, there is a `license` field you must fill, we will support all kind of licenses such as [Creative Commons](https://creativecommons.org/) and we will extend Creative Commons.
- For me, NFT is a kind of licence. For example: [(UN)LOCKED: Memories of Wuhan](https://qiwa.re/scale/wuhan/) is an NFT and open-access pdf in IPFS, if you buy the NFT, their license: `NFT Token holders can: • create derivatives of the work (printed editions, translations, etc) • transfer or sell the token with these additions • issue new tokens based on the derivatives`
- I am also creating a lot of licenses, which extend Creative Commons with incentive mechanism. (Still in survey stage)
- All data/links in the search engine will have a license. Many of them will have web3 wallet.

## What do people need?
- What is in need by Authors and Creators? They need readers and supporters. And?
- What is in need by explorers/readers/users?  Good articles/works. Good UX. And?
- What is the most exciting feature?  For me, it is web3-donate and semantic-search. What about others' demands?

## The relationship between dweb search engine and decentralized content communities?
- We talk a lot with decentralized content communities. We will start with rss and license.
- Creating a web3 forum(content communities) is still hard for some curators. People still use tools such as discord/clubhouse (they are cool but not cool enough).
- We are cooperating with a team focus VR-content-community based on mozilla hubs. 
- We like indie blogs and RSS. We will support and serve more authors. New RSS and [jamstack](https://jamstack.org/) could be better than SNS this time.
- Some forums are based on [ActivityPub](https://www.w3.org/TR/activitypub/), [ssb](https://scuttlebot.io/), [OrbitDB](https://orbitdb.org/), [dfinity](https://dfinity.org/), some pursuit [webmonetization](https://webmonetization.org/) and [webmention](https://webmention.io/), some are exploring all kinds of web3-donate-button, some are trying to do better on [Decentralized Recommender Systems](https://arxiv.org/abs/1503.01647). We will help discover and co-build what is cool for the future content-conmunities.

## How does the project relate to filecoin?
- We tried to find good ways to promote clients add metadata in the dweb search engine we are building, we will make some airdrop for those who help add metadata with the granted tokens.  And if metadata is added, the miner who stores the data maybe will get retrieval rewards from users. The dweb search engine could be a Dapp for [Filecoin Retrieval Market](https://spec.filecoin.io/systems/filecoin_markets/retrieval_market/)
- We will also add the dweb search engine db dump(jsonl format) to filecoin. Maybe we should apply for [filecoin-plus](http://plus.fil.org/) data-cap.
- The key point is how to make the dweb search engine(and dweb data) more and more useful and stable. I will try if we can cooperate with the teams in [slingshot](https://slingshot.filecoin.io/). And we are also helping to store data in filecoin for a longer time. [Discussion about maximum sector lifetime extending](https://github.com/filecoin-project/FIPs/issues/54)(My issue about extending deals for more than 5 years, Juan Benet is also in this discussion.)
- As the filecoin is promoting the usage of [NFT.storage](http://nft.storage/), the search engine will also consider adding Filecoin-NFT in the search result.
- The search engine has been added deal-related API too, some of the tokens will be used to keep storing data in filecoin. And we will also explore if [webmonetization](https://webmonetization.org/) is suitable.


## Recent Advances in Deep Search Engine: An Overview
This is the title of a paper maybe I will use in the future. The above are some materials I will include.
### Introduction
### Related works
### Recent Advances

## References
- I forget a lot of links, I will append them and more links that inspire me.
- [Dweb Articles](https://hacks.mozilla.org/category/dweb/)
- [IPFS - Content Addressed, Versioned, P2P File System](https://arxiv.org/abs/1407.3561)
- [Decentralized Search on Decentralized Web](https://arxiv.org/abs/1809.00939)
- [Description of the YaCy Distributed Web Search Engine](https://www.esat.kuleuven.be/cosic/publications/article-2459.pdf)
- [Decentralized Search on Decentralized Web](https://arxiv.org/pdf/1809.00939.pdf)
- [Framework for a Decentralized Web](https://ieeexplore.ieee.org/abstract/document/9315032)
- [Web 3.0: The Decentralized Web Blockchain networks and Protocol Innovation](https://ieeexplore.ieee.org/abstract/document/8441990)
- [Semantic Web and Peer-to-Peer: Decentralized Management and Exchange of Knowledge and Information](https://link.springer.com/book/10.1007%2F3-540-28347-1)
- [The Web Browser as Distributed Application Server: Towards Decentralized Web Applications in the Edge](https://dl.acm.org/doi/abs/10.1145/3301418.3313938)
- [Searching Ethics: The Role of Search Engines in the Construction and Distribution of Knowledge](https://link.springer.com/chapter/10.1007%2F978-3-540-75829-7_5)
- [alternative-internet](https://github.com/redecentralize/alternative-internet)
- [Locking the Web Open: A Call for a Decentralized Web](http://brewster.kahle.org/2015/08/11/locking-the-web-open-a-call-for-a-distributed-web-2/)
- [Locking the Web Open, a Call for a Distributed Web](https://blog.archive.org/2015/02/11/locking-the-web-open-a-call-for-a-distributed-web/)
- [Locking the Web open: Why we need to rethink the World Wide Web](https://thenextweb.com/news/locking-the-web-open-why-we-need-to-rethink-the-world-wide-web)
- [Want to help build a distributed web?](https://blog.archive.org/2012/02/15/want-to-help-build-a-distributed-web/)
- [Siteless Website Possible? If bittorrent is a fileserver without a server, what about a website without a site?](https://blog.archive.org/2012/10/22/siteless-website-possible-if-bittorrent-is-a-fileserver-without-a-server-what-about-a-website-without-a-site/)
- [Filecoin Research | Discovering the predicates that enable Filecoin.](https://research.filecoin.io/)
- [Stanford Seminar - Locking the Web Open--a Call for a New, Decentralized Web](https://www.youtube.com/watch?v=ZUEWC6dUScQ)
- []()
