# ROS System Architecture Diagram

This document illustrates the high-level architecture of the Route Optimization System (ROS), highlighting the relationship between the parallel solvers (S1-S4) and the Meta-Selector.

```mermaid
graph TD
    %% Nodes
    Input[("📦 Input: Monthly/Daily Orders")]
    
    subgraph Preprocessing_Layer
        DataClean[Data Cleaning & Standardization]
        VehicleMatch[Vehicle Capacity Matching]
    end

    subgraph Solver_Pool ["⚡ Solver Pool (Parallel Execution)"]
        direction LR
        S1["S1: Exact Solver<br>(MIP / Branch-and-Cut)"]
        S2["S2: ALNS Heuristic<br>(Adaptive Large Neighborhood Search)"]
        S3["S3: The Flash (Deep Learning)<br>(GNN + Stochastic Sampling)"]
        S4["S4: Greedy Baseline<br>(Constraint-Aware Constructive)"]
    end

    subgraph Meta_Layer ["🧠 Meta-Selector Engine"]
        Validator{Constraint Check<br>(Vehicle Limit & Loading Rate)}
        CostComp{Cost Comparison<br>(Minimize Total Freight)}
        Selector[Best Solution Selection]
    end

    Output[("🚀 Output: Optimal Dispatch Plan")]
    DB[(Global Database)]

    %% Edges
    Input --> DataClean
    DataClean --> VehicleMatch
    VehicleMatch --> S1
    VehicleMatch --> S2
    VehicleMatch --> S3
    VehicleMatch --> S4

    S1 --> Validator
    S2 --> Validator
    S3 --> Validator
    S4 --> Validator

    Validator -- "Valid & High Loading Rate" --> CostComp
    Validator -- "Invalid" --> Discard((Discard))

    CostComp --> Selector
    Selector --> Output
    Output -.-> DB
    
    %% Styling
    classDef input fill:#f9f,stroke:#333,stroke-width:2px;
    classDef solver fill:#e1f5fe,stroke:#0277bd,stroke-width:2px;
    classDef meta fill:#fff9c4,stroke:#fbc02d,stroke-width:2px;
    classDef output fill:#e8f5e9,stroke:#2e7d32,stroke-width:2px;

    class Input,DB input;
    class S1,S2,S3,S4 solver;
    class Validator,CostComp,Selector meta;
    class Output output;
```

---

### Component Overview

1.  **Input Layer**: Receives standardized order data.
2.  **Solver Pool**: A parallel system integrating classic Operations Research (OR) and AI methods.
    *   **S1 (Exact)**: Global Optimum for small sets.
    *   **S2 (ALNS)**: High-performance heuristic for large sets.
    *   **S3 (AI)**: Deep Learning based instant solver.
    *   **S4 (Greedy)**: Fallback logic.
3.  **Meta-Selector**: An ensemble engine that selects the optimal dispatch plan based on real-time cost analysis and constraints.
