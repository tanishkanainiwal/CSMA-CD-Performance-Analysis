# Performance Analysis of CSMA/CD Protocol

## Overview
This project focuses on the mathematical modeling and simulation of the Carrier Sense Multiple Access with Collision Detection (CSMA/CD) protocol. The core objective is to analyze the performance of local area networks (LANs) by evaluating the inherent trade-off between network Throughput (S) and Average Packet Delay (D).

## Simulation Approach
The simulation was strictly built using **OMNeT++**. 
* Initially, the standard INET framework was evaluated, but it inherently supports only 1-persistent CSMA/CD. 
* To accurately model **non-persistent** behavior, custom C++ modules (`.cc` files) were developed for the network clock, communication medium, and individual nodes.
* Network parameters included a slotted time architecture, fixed packet sizes (15360 bits), and a 10 Mbps data rate.

## Mathematical Modeling
The theoretical analysis relies on several key mathematical assumptions to simplify complex real-world traffic:
* **Traffic Model:** Approximated using an infinite population model with a Poisson process for packet arrivals.
* **Delay Analysis:** Utilized Markovian assumptions and transition probability matrices to determine the stationary probabilities of backlogged devices.
* **Little's Theorem:** Applied to calculate average packet delay ($D = N/S$).

## Results & Key Takeaways
* Successfully plotted the Throughput-Delay trade-off curves for various retransmission probabilities.
* Demonstrated that CSMA/CD achieves significantly higher capacity compared to standard CSMA by clearing the channel faster after a collision.
* Highlighted that balancing the retransmission probability is crucial for optimizing network capacity while keeping user delays manageable.
