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
* Failure
* Recovery
* Fault Injection
* Process Manager
* Compiler
* Wrappers for fortran

How this framework support different Fault Tolerance mechanisms.

experiments

* Only Replication
* Only Checkpointing
* Only ULFM / process killing and how this framework takes over
* Combination of these

## Future Work
* Failure Predictions
* More intelligent process manager
* Handling communicator split
* Compatibility with more Async MPI_I* functions
* Optimizing heap segment container storage for fast insertion/deletion.
* MPI_ANY_SOURCE