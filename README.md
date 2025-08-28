

---

# Investigating Quantum Machine Performance in Generating Graph States: A Study on Fidelity

## Overview

This project investigates the performance of quantum computers in generating **graph states**, with a focus on measuring their **fidelity** against ideal target states. Graph states are highly entangled quantum states used in quantum information processing and serve as a basis for error correction, measurement-based quantum computation, and quantum communications.

By preparing graph states on IBM Quantum devices and analyzing them through **state tomography** and **fidelity calculation**, this study evaluates how well different machines perform and identifies the impact of graph structure (vertices and edges) on fidelity outcomes.

---

## Objectives

* Generate multiple types of graph states (2-qubit, 3-qubit, 4-qubit, and 5-qubit).
* Perform **quantum state tomography** to reconstruct density matrices.
* Calculate **state fidelity** to compare experimental states with theoretical ideals.
* Compare the performance of different IBM Quantum devices (ibm\_lima, ibm\_belem, ibm\_quito, ibm\_manila).
* Analyze how graph size and complexity (vertices & edges) affect fidelity.

---

##  Methods

1. **State Preparation**

   * Graph states were generated using Hadamard and Controlled-Z (CZ) gates.
   * Circuits implemented for 2–5 qubit systems with varying edge connections.

2. **State Tomography**

   * Used Qiskit Experiments’ `StateTomography` to reconstruct density matrices.
   * Applied maximum-likelihood estimation (MLE) to ensure physical states.

3. **Fidelity Calculation**

   * Fidelity between the experimental and ideal states computed as:

     $$
     F(\rho, \sigma) = \Big( \text{Tr}\sqrt{\sqrt{\rho}\sigma\sqrt{\rho}} \Big)^2
     $$

4. **Comparison**

   * Fidelity scores analyzed across devices and graph structures.
   * Impact of qubit count and edge density examined.

---

## Results Summary

* **Small graph states (2–3 qubits):** High fidelity (>0.7–0.9).
* **Larger graph states (4–5 qubits):** Fidelity dropped significantly (<0.55 for 4-qubit with 6 edges, <0.33 for 5-qubit).
* **Trend:** More vertices and edges → higher noise → lower fidelity.

---


## Key Findings

* **Fidelity decreases with system size.**
* **More entangling gates = more noise accumulation.**
* Different IBM machines show **varying stability** for certain graph states.
* Suggests **hardware-specific optimization** is necessary for reliable quantum state preparation.

---

## References

* Nielsen & Chuang, *Quantum Computation and Quantum Information*
* Qiskit Experiments Documentation

---



