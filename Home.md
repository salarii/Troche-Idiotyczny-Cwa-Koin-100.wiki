## **Ratcoin - distrubuted micropayment system**

### Table of contents:
* [**Key futures**](https://github.com/salivan-ratcoin-dev-team/ratcoin/wiki/Key-futures)
* [**Documentation**](https://github.com/salivan-ratcoin-dev-team/ratcoin/wiki/Documentation)
* [**How to compile**](https://github.com/salivan-ratcoin-dev-team/ratcoin/wiki/How-to-compile)
* [**How to install**] (https://github.com/salivan-ratcoin-dev-team/ratcoin/wiki/How-to-install)
* [**Contributors & contact**] (https://github.com/salivan-ratcoin-dev-team/ratcoin/wiki/Contributors-&-Contact)







[W pliku PDF](https://www.dropbox.com/s/usg57mtoscb47z3/post.pdf)
[**auuu**](https://github.com/salivan-ratcoin-dev-team/ratcoin/wiki/Documentation)
[**auuu2**](https://github.com/salivan-ratcoin-dev-team/ratcoin/wiki#trackers)

Drop creation of documentation for a while. I am preparing myself for actual development, do some planing and setup. I will start real work in May, since I will have much more time then.

As of yet I don't have time to start any development (maybe  during summer)
but I hope to  gather here all my ideas to formulate some kind of manifesto or specification and put it under community critics before I will start with anything
The purpose of the system:
* start with intrinsic value ( those are bitcoins locked forever in the ratcoin origin address which is effectively dead (with no known private key) )
* no block chain
* no miners 
* enable dust operations with huge bandwidth at reasonable fee, hence software developers could include ratcoin payment processors in theirs application, enabling app users to feed application with some amount of coins in order use it for hour or two legally
* 1 satoshi equal 1 rat
* general idea is to not put strict rules on monitors (rather to apply Darwin's law)
* I hope that network  will regulate itself base on greed, trust and reputation of the system members.
* just experiment, maybe one day became something meaningful

### network topology overview:
![](http://s14.postimg.org/ejb72p2lt/topology.png)

###There are few  kinds of participants in this network:

### Trackers
Tracker should handle as many connection from nodes as possible in order to earn some coins. After gathering a bunch of them, it would  pack  and  send them to others, valid or even invalid trackers to let  them know about. Delivering protocol would base on  fact that tracker have to process transactions  from other  tracers, otherwise they may be outlawed by monitors( after some complains from other tracers ). Any  kind of  fraudulent  or suspicious  behavior  should  be noticed  and  reported  to  monitors, in case  of  contradictions  tracker may be  willing  to  ask monitors  about  other counter parties  and  play  accordingly. In  general  all reputable  trackers should  confirm  that  given  transaction  is valid ( there was no double spending and  hashes are correct ) produce and send back valid  transaction token  in  order  to  confirm it  finally when ack arrives. In case of  malfunctioning of  some trackers  operation could be suspended and trackers may  want  to  determine  if  reason  of  problem  was   double  spending  initiated  by node  or some kind  of  fraudulent behavior of  one  or  more  tracker. Monitors have important role during resolution of conflict -  they determine which trackers are misbehaving  and penalize their reputation ranking. 
Tracker  need   to  communicate  with  monitors  via diagnostic  protocol. This is needed for monitor to determine  network health  and  for tracker to  keep high reputation.
Tracker may charge whatever they want for transactions, however there is competition between  them - node obviously will try to find one with both decent reputation and low price. Expensive trackers even if they have high  reputation, may have hard times to process reasonable amount of transactions. Trackers with low reputation may be willing to reconcile. In  order  to  do so, they may  ask  other more reputable ones for guidance  or  monitor for tips how to proceed.
![](http://s23.postimg.org/fcv20cb9n/tracker.png)
Identification:
Every tracker and monitor has their own unique private and public key, ranking is based on public keys rather than IP addresses. Any important control message should be encrypted. It is important to store messages for some time, because when problems arise they serves during investigation procedure.
![](http://s24.postimg.org/azix4nynp/encryption_chain.png)
### Monitors
Monitors are looking into trackers activity, ranking them according to some internal regulations( basically check how given tracker behaves ant rate them properly, idea is to outlaw some destructive trackers before  they will cause serious damage ), measuring  statistic and health of network. They also are charging 3-rd parties like exchanges, trackers, or nodes for auditing services, if those need to use given monitor service.
![](http://s4.postimg.org/426x4vuel/reputation_Ranking.png)

![](http://s28.postimg.org/zab4ffq59/recomended_Reputation_Progres.png)

Exchanges: Since coins can't be converted back to bitcoins, there is need  to trade them on exchanges.
I imagine that an exchanges have initiative to pay the most prominent monitors for proper audit. The reason of this is to create perception within traders that system is reliable and stable, although in fact it is as strong as its participants. So playing with better ones make whole business more robust.
I estimate that market value of one rat coin should be around 75-80% of satoshi

### Nodes
Node perform wallet management, keep balance, send transfers. In order to perform its duties correctly node should establish  connections with most reliable  trackers. In case of  performing transfers it is also important to find the cheapest solution available.
In order to achieve those goals, user may want to find trackers manually or use monitors. Node may ask any tracker about any balance in case of lack of cooperation. It may complain about tracker behavior to monitor.
In this network one never really knows if transaction  happens. Parties may agree that transaction is valid if, for example, top 10 reputable trackers accepted it, but those issues are pretty arbitrary in this environment and should be object of some kind of consensus.
If, for example, transaction stalls and even most reputable tracker can't agree, after some time monitors will resolve issue and new  10  most reputable trackers emerge soon with the same version of truth. At that point others will have to comply to regain reputation.
Theoretically may happened, that transaction is partially accepted by network, but network is not able to resolve who have made  mistake. This scenario  is possible  if a lot of trackers, monitors and nodes are malfunctioning and conduct fraudulent activities. In this case there is always chance that there will be a monitor which diagnoses issue properly and all honest  participants will unite around this truth in order to defend health of the network (and value they buried here).
![](http://s29.postimg.org/5j5o3z2on/origin_Address.png)
The roots of intrinsic value of ratcoin environment are inputs (from bitcoin blockchain) of 
transactions to the ratcoin origin address, which are copied to ratcoin environment. In charge of this activity will be trackers which would scan the ratcoin origin bitcoin address for incoming transaction.
Balance on ratcoin side will be equal to bitcoin which have been sent. It should be possible to reclaim them in ratcoin realm using the same private keys.
### Storing transactions
Transaction would be stored by trackers or eventually by  monitors if they feel need for this. Encryption used would be the same as in bitcoin network for obvious reasons ( bitcoin  private keys have to work )
There is no need to keep track  of all operations, what matters is balance, the current balance have to be equal amount stored already in the ratcoin network origin address
In general the current state of network is something arbitrary, any participant could have its own version of truth, but some versions will be always different, hence reputation is the way to distinguish better truth.
Typical transaction flow ( simplified version, this is vital so I will elaborate over this more at some point ):
* node try to find reputable and cheap tracker
* generate three outputs transaction, one output will be destination address, second fee for tracker balance address, the rest send back to its own wallet.
* tracker than  waits, bundle  all  recent  transactions and transmits them in one chunk to the network, other trackers are oblige to transmit it further( if monitors find out that some tracers failed to do so without the reason they are immediately outlawed ).

![](http://s3.postimg.org/s7159327n/transaction_Propagation.png)

Every tracker after sending transactions waits to get back ok_token or fail_token( in case of double spending or fraudulent behavior of tracker ). Tracker  can  generate  ok_token when all his neighbor already know about given transaction and  consider them as valid. 
When origin tracker gets ok_token or fail_token from all trackers, ok_token is sent back to tracker which has informed about transaction. When it gets ok_token or fail_token from all trackers, origin tracker is sending commit or no_commit token ( this only after audit ) that ends transaction.
If during above procedure participating tracker recognizes, that it receives improper tokens, it initiates audit procedure, that may end up in clearing the issue by monitors.
![](http://s30.postimg.org/pgfv06on5/typical_message_exchange.png)

After some time node may ask the most reputable trackers if the transaction happened, the same procedure may be done by receiving node in order to prove transaction existence
In case of problem with overflowing network, participants may try to stall each other or try negotiate some less rough timing. If any participant can't keep up with network for prolonged time its reputation will inevitably drop ( exception from  this are nodes which would be slow ).
Sending ack token and double spending token condition:

![](http://s16.postimg.org/5lqsq2n1x/ack_token.png)


![](http://s27.postimg.org/5wv6wqgqb/double_Spending.png)

### Problem handling
Network contains certain amount of independently working trackers. In such environment it is very hard to spot and eliminate fraudulent behavior. Examples of fraudulent behaviour and ways to solve issue:
* rejection to connect or update for new network participants
* staying  mute toward some trackers, isolating them  
* creating fraudulent information in order to cause disruption of transaction processing
* laying about cheating  behavior of honest nodes in order to decrease their ranking
* fail to cooperate with monitors
* huge delays ( this is rather hardware or badly written software problem )

Typical method for solving such problems is to analyze messages sent between trackers by the monitor. Messages are signed, so monitor can recreate conditions that existed at the time of problem appearance and find source of the issue.
![](http://s30.postimg.org/ouvhhtiyp/problem_solving.png)
In more complex situation there may arise need for monitor to step in and create so called fake tracker( or investigation tracker )
The fake tracker try to  establish connections with trackers, which experienced communication problems and have been complaining about their counter party. The fake tracker triggers investigation procedure after connection is established.
![](http://s18.postimg.org/b8qvm0gpl/mute_problem.png)

Investigation procedure  fallows those rules:
* Both  parties get virtual reputation penalty ( which  is proportional  to committed offense )
* Fake tracker  performs  normal activities trying to reproduce condition under with previous problems arouse
* Fake tracker  performs its  activities  as  long as following conditions will be meet: a) Virtual penalty will be outweigh by new reputation point ( in general nodes gets reputation with time whenever they work correctly and there are no complains ) investigation procedure finishes and nodes  are  considered to be honest; b) One or both parties are malfunctioning, in this case penalty is induced. If charges are serious, for example tracker refuses to transmit transactions, its reputation is zeroed and status  changed to outlawed( other trackers may safely refuse to work with the outlawed . Whatever is the penalty  this concludes investigation procedure.

Outlawed trackers in order to regain reputation should possibly wait some period of time. After that they get some very low reputation, than synchronize their transaction history and start normal operations.

### Transaction problem
I will refer  here to  transaction but  it may be easily thought as bundle of  1000 transactions
Another critical problem may be undelivered transactions. This may happened when handful of trackers confirm a transaction correctly but those on borders fail to transmit it further.
In this case monitor should gather transaction tokens which have been sent, deducing from content and try to find out which trackers have failed to promote transaction to the other members of network
Tracker in general  can't refuse connection if proposed, so if any tracker has only one connection it is very probable that soon it will be outlawed based on fact that it is not verbose enough.
In general, if tracker produce ack_token but  transaction will not reach the most reputable tracers and at the same time investigation shows that the tracker was not verbose enough, it immediately suffers severe penalty.
Then some kind of roll back or retransmission attempt will be made to fix issue. In general if originating tracer fail to deliver for prolonged time, it will be also penalized.

For example:
Two honest trackers have been outnumbered by three malfunctioning and transaction haven't reached any further then those five. After investigation two malfunctioning trackers were outlawed.
 Now origin tracker have better environment but it knows that it has to try harder to deliver transaction otherwise it also may end up outlawed.
Hence it asks monitor for list of top 3 trackers in order to work with best what available. Those are honest so soon transactions spread along network and the originating node is satisfied.
In this scenario we can speculate that the originating node used services of some marginally known tracker. It was risk because those may be less reliable and propagation of transactions last longer.

In case of failure of the originating tracker in delivery of a transaction, it is outlawed and his duties fall on second which was informed about transaction after him ( but originating tracker was paid for delivery, so it is rather wrong turn of action for this second tracker, hence there is initiative for honest trackers to detect and take down ones who don't put enough effort.. at the same time price for auditing transaction have to be affordable to stay competitive with more shady trackers ).  

A tracker is obliged to participate in synchronization with new network members. It creates copy of its balance attach  time stamp to it and send it to requesting tracker. It is up to new member to keep up with new transaction which take place  after given time stamp. Synchronization is heavy so it is low priority task for network it may be stalled for some time with low penalty.

Since a tracker especially minor ones can be easily omitted  during a transactions bundle broadcasting, all tracker are obliged to  inform about processed tokens if asked. If given tracker notice lack of given token, in its record, it may request its content. This is higher priority task so potential penalty for stalling is more severe than in case of a synchronization request.
.
.
![](http://s30.postimg.org/4gnb21sup/update_Transaction_Procedure.png)
