# Efficient Cache Management in Federated Edge Networks

Institution: Indian Institute of Technology Kanpur  
Supervisor: Prof. Rajesh M. Hegde  
Project Duration: May 2025 – Present  


---

## Project Description

This project addresses the challenge of intelligent and privacy-preserving content caching in Fog Radio Access Networks (F-RANs). By leveraging Federated Learning (FL), we develop a decentralized framework for predicting regional content demand and adaptively allocating cache storage across fog nodes. The approach aims to minimize network traffic and latency, while preserving user data privacy.

The system jointly optimizes content placement and cache allocation using heuristic algorithms, improving cache hit rates and reducing dependency on cloud infrastructure.

---

## Objectives

- To design a resource-efficient cache management strategy in federated edge networks.
- To implement federated learning for demand prediction, preserving user privacy by avoiding central data aggregation.
- To develop adaptive content retrieval and placement algorithms that account for network traffic, content popularity, and storage constraints.

---

## Methodology

### 1. Federated Learning-Based Demand Prediction
- Implemented a federated framework in which local models are trained on user devices and aggregated on fog nodes.
- Adopted the FL paradigm to predict region-specific content popularity distributions without compromising privacy.

### 2. Joint Optimization of Storage and Placement
- Formulated the problem as an Integer Linear Programming (ILP) model.
- Developed two heuristic solutions:
  - A Greedy Caching Algorithm based on global popularity.
  - A Knapsack-Based Algorithm using local (FL-predicted) popularity metrics.

### 3. Adaptive Cache Retrieval Strategy
- Enabled cache refreshing and content migration based on changing demand patterns.
- Simulated dynamic content requests using real-world datasets.

---

## Technical Implementation

- Developed using Python 3.8+
- Libraries: NumPy, Pandas, Scikit-learn, Matplotlib 
- Dataset: MovieLens 1M, used to simulate realistic user content requests and validate federated prediction

---

## Results

- Achieved a 10% reduction in overall network traffic through predictive caching.
- Improved average cache efficiency by 15%, increasing effective cache utilization from 350MB to 500MB.
- Reduced content retrieval latency by ensuring localized and demand-aware content placement.
- Demonstrated scalability and near-optimal performance in comparison to baseline and oracle models.




