
- One or more nodes may propose values, and a consensus algorithm decides on one of those values
- Must satisfy the following properties:
	- Uniform agreement: No two nodes decide differently
	- Integrity: After a node has decided one value, it cannot change its mind by deciding another value
	- Validity: If a node decides value v, then v was proposed by a node
	- Termination: Every node that does not crash eventually decides a value