# Project5: Transaction Logging & Recovery

## Table of contents

* [1\. Abstract](#1-abstract)
* [2\. Background knowledge](#2-background-knowledge)
  * [Transaction](#transaction)
  * [The Logging Protocol](#the-logging-protocol)
  * [The Recovery Protocol](#the-recovery-protocol)
* [3\. How to solve](#3-how-to-solve)
* [4\. Result](#4-result)

## [1. Abstract](#table-of-contents)

The objective of is project is implementing logging and recovery protocol which is called ARIES.

## [2. Background knowledge](#table-of-contents)

### [Transaction](#table-of-contents)

Transaction is an abstraction for dealing with multiple query concurrently. It has properties that is called ACID. We need to preserve these properties for correct operations.

The ACID is an acronym of Atomicity, Consistency, Isolation, Durability. 

**Atomicity:** All actions in the transaction happen, or none happen (All or Nothing).

**Consistency:** If the DB starts out consistent, it ends up consistent at the end of transaction

**Isolation**: Execution of each transaction is isolated from that of other transactions.

**Durability:** If a transaction commits, its effects persist.

But in this project, we are not in the concurrent environment. What we need to preserve are atomicity, consistency, durability, without isolation. The logging and recovery protocol is an implementation for preserving the properites.

### [The Logging Protocol](#table-of-contents)

We will use steal, no force policy. The steal policy is that a dirty page can be written to disk when it has a data of working(=not yet committed) transaction. The no force policy is that making disk writes as little as possible. The force policy will write changed data of database to a disk at every update. The no force policy does not write data disk at every update. It writes data when it only needs to be. Below is the two points of disk write.

**The Write-Ahead Logging (WAL)**

The principle: Logs should precede corresopnding data.

1. It forces the log record for an update before the corresponding data page is written to the disk.
2. It forces all log records for a transaction before commit.
   I.e. transaction is not committed until all of its log records including its “commit”
   record are on the stable log.

### [The Recovery Protocol](#table-of-contents)

Now we have logs. When DB is crahsed, these logs are used for recovery. There are two recovery policy.

**Redo-Winner**

The first is the redo-winner procotol. A winner is a committed transaction, and a loser is an uncommitted transaction when the DB system is crashed. The redo-winner protocol is that a recovery system only covers logs of winner transactions. 

Before starting, analysis is needed to distinguish which transactions are losers or winners.

**ARIES (Repeating History)**

The repeating history which is called as ARIES(*Algorithms for Recovery and Isolation Exploitting Semantics*) is a second recovery protocol. This protocol is mostly used nowadays. The recovery system covers all of the logs without distingushing winners and losers.

The analysis pass for detecting winners and losers is optional for ARIES.

## [3. How to solve](#table-of-contents)

developing...

## [4. Result](#table-of-contents)

developing...

