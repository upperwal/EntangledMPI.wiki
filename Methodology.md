# Title

## Abstract
## Introduction
## Background
  * Process failure
  * Replication
  * Redundancy
  * Checkpoint
  * ULFM
	- What is ULFM?
	- What functionalities are supported?
	- Explain different functions in detail
	- How ULFM is used
	- MPI_* functions pseudocode [imp]  [Special case for send/receive and collective calls]
	- Explain above in detail [imp]
## Design
  * Process Replication [talk about different mapped regions and how user segment is totally different]
	- Stack Seg Replication
	- Heap Seg Replication
		- Pointers by value to functions
	- Data Seg Replication
  * Integrating ULFM
    - MPI_* Algorithm design
    - Special case for send/recv
    - comm err handler
  * Checkpointing

## Experiments
  * Setup
    - Computation configuration
    - Failure Model
  * Plain run with n order redundancy [n = 1, 2, 3]
  * n order redundancy with fault injection
     - random faults [kill any]
     - kill the job with > 1 ranks [no fail stop]
  * n order redundancy with replication map update
  * n order redundancy with replication map update and fault injection

## Future Work
  * Failure Predictions
  * More intelligent process manager
  * Handling communicator split
  * Compatibility with more Async MPI_I* functions
  * Optimizing heap segment container storage for fast insertion/deletion.
  * MPI_ANY_SOURCE


***


* Terminologies
	- Job
	- Node
* Constraints
	- ASLR [drawback]
	- Stack Smashing problem [drawback]
* Process Replication [talk about different mapped regions and how user segment is totally different]
	- Stack Seg Replication
	- Heap Seg Replication
		- Pointers by value to functions
	- Data Seg Replication
* Full context Checkpointing
* ULFM
	- What is ULFM?
	- What functionalities are supported?
	- Explain different functions in detail
	- How ULFM is used
	- MPI_* functions pseudocode [imp]  [Special case for send/receive and collective calls]
	- Explain above in detail [imp]
* Failure Model
* Recovery
* Fault Injection
* Out of the box support
* Process Manager
* Compiler
* Wrappers for fortran

How this framework support different Fault Tolerance mechanisms.

experiments

* Only Replication
* Only Checkpointing
* Only ULFM / process killing and how this framework takes over
* Combination of these

