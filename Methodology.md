# Title

## Abstract
## Introduction
## Background
  * Process failure
    - Intro
    - Failure Prediction
  * Checkpoint [Recovery]
  * Replication
    - Redundant Computaion
  * ULFM
	- What is ULFM?
	- What functionalities are supported?
	- Explain different functions in detail
	- How ULFM is used
## Design
  * Adaptive Process Replication [talk about different mapped regions and how user segment is totally different]
	- Stack Seg Replication
	- Heap Seg Replication
		- Pointers by value to functions
	- Data Seg Replication
  * Integrating ULFM
    - Basic Design
    - comm err handler
    - MPI_* functions pseudocode [Algorithm design] [imp]
    - Explain above in detail [imp]
    - Handling Collectives
    - Special case for send/recv
  * Checkpointing
  * Restart on failure 
## Checkpointing and Restart
  * One process failure [if job has more than 1 ranks]
  * All process [rank] failure in a job [Fail Stop]
  * More inter checkpointing time because of replication
## Others
  * Fortran wrapper
  * Process Manager

## Experiments
  * Setup
    - Computation configuration
    - Failure Model [Fault Injection]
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
* Out of the box support
* Compiler

How this framework support different Fault Tolerance mechanisms.


