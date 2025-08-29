***Superdense Coding Implementation***  

This is an implementation of the Superdense Coding protocol using Qiskit's AER simulator.

Superdense coding is a quantum communication protocol that allows transmission of 2 classical bits of information using only 1 qubit, provided Alice and Bob share a pre-established entangled pair. 
The protocol begins with Alice and Bob each holding one half of a Bell state. Alice encodes her 2-bit classical message by applying specific Pauli operations to her qubit based on the message. She then sends her qubit to Bob, who performs a Bell basis measurement on both qubits to decode the message. This protocol demonstrates how quantum entanglement can enhance classical communication capacity.
The implementation's outputs are:
1.	Quantum circuit.
2.	Decoded message recieved by Bob and the corresponding percentage of shots.
The user selects Alice's message and the total number of shots for simulation.