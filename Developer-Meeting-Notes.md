### Sep 22

* Auditors: language, library
    * Synchronize between auditors and the key server? Raft algorithm? How is CoSi doing?

* Collectively work on [#82](../issues/82) / [#86](../issues/86)

* APB: document hacking on TM with github OTR

* golang client
    * client library
    * coniksclient command line interface
    * this informs the api to expose to cgo

* Does the client need an initial STR "baked in"? (prevent re-use of an "old" registration)

* Possible attacks:
    * username is registered at an earlier epoch, then removed, can the server equivocate? Can this be detected via auditors? The only way that clients can know about the equivocation is to verify the proof itself. What exactly is "the proof"? Still not sure this can't be detected by querying auditors.

* Auditor distribution: consensus based? partitioning attacks? We should open an issue for this.

### Sep 1
* Pulls
    * [#74](../issues/74) is the only blocker to release
    * [#68](../issues/68) general vs specific (reg proxy) limitations (done)

* CoSi integration - how would such a protocol extension look like? how does it interoperate with existing features such as TBs and auditors?
    * for tbs, prefix bits or send to different endpoints to distinguish what's being signed collusion? (can someone summarize?)

* Organize open issues by milestone
    * Start with 0.1.0 for initial release (done)

* Client failure modes - what to do if the CONIKS server is unreachable? early (small) user/usability tests for that case?
    * (huy's note - just write down my thoughts): for TM, it could be fall back on the current key verification mechanism
    * Question: What if the client has never done *any* verification of the key (not even SMP or manual)?
    * UI/UX: a slider for user to choose the security level (much like Tor Browser)

* Server system requirements
    * Intially, relax server availability requirements
    * Replication seems too cumbersome given the current user base size
    * Possibly run separate servers for different protocols

* Some "initial" discussions over [#30](../issues/30)  & [#17](../issues/17) - multiple devices
    * possibly use instance tag from OTRv3 for device IDs
    * handle@twitter.com/twitter+deviceId   (everthing after / is ignored until we fix [#17](../issues/17))

* Plan for the first pre-release of coniks-go
    * What happens when we hit loadedEpochs limit?
    * Include the db backend hook in this first release (e.g. look at [Keybase interface](https://github.com/keybase/go-merkle-tree/blob/master/interfaces.go)) 
    * For first version: just keep everything in memory and dump it regularly to a blob

* Agreement on [#70](../issues/70)?
    * document client operations before trying to design the api to expose from the server (arlo's wish) -> Readme.md in client package

* Move meeting time to 30 min later

<iframe src="https://etherpad.wikimedia.org/p/coniks-go-meetings"></iframe>