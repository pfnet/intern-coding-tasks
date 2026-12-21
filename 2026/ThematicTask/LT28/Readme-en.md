# LT28 Speeding up/improving throughput in universal machine learning interatomic potential (MLIP) services for Universal Atomistic Simulator Matlantis

## Coding Task
For this theme, solve the following two tasks.
- Task 1: (Undisclosed problem)
- Task 2: Factory Anomaly Detection

Please provide your solution using one of the following languages:
- Python3
- Rust
- C++
- Go

## Thematic Task
Answer at least one of Tasks 1 and 2 based on your interest. You may answer both.

### Task 1-1 Neighbor List Construction

Implement a program to construct a neighbor list for an atomic system under the following conditions.

- Please submit a `.ipynb` file or source code.
- `neighbor_list.ipynb` is provided only as a template. Its use is optional; you may submit your own file structure.
- You are **not limited to Python**. You may use any language such as C++, Rust, Julia, etc.
- However, please ensure that results (output, execution times, and verification results) are clearly presented in your submission.

**Input:**
- N atom positions as **fractional coordinates** $\\{s_{i,1}, s_{i,2}, s_{i,3}\\} \in [0, 1)^3$
- Lattice matrix `H` (3×3, rows are lattice vectors $\mathbf{a}$, $\mathbf{b}$, $\mathbf{c}$) for a hexagonal cell:
  $a = b \ne c$, $\gamma = 120^\circ$, $\alpha = \beta = 90^\circ$. Cartesian position: $\mathbf{r}_i = \mathbf{s}_i H$
- A cutoff radius $r_{\rm cut}$ in real (Cartesian) space

**Output:**
- For each atom $i$, the indices and real-space distances of all neighbor atoms $j \ne i$ within $r_{\rm cut}$

**Requirements:**
- Periodic boundary conditions must be handled correctly. For a non-orthogonal cell, apply the minimum image convention in **fractional coordinate space**.
- $r_{\rm cut}$ is guaranteed to be smaller than the interplanar spacing of each face of the unit cell.
- First implement an $O(N^2)$ brute-force version, then implement an algorithm with better asymptotic complexity (e.g., cell list)
- Verify that both implementations agree on a small test system
- Benchmark both implementations for N = 500, 2000, 8000, 32000 and report wall-clock times

### Task 1-2 (bonus) Energy and Force Computation with the Lennard-Jones Potential

Using the neighbor list from Task 1-1, implement a program to compute the total potential energy and per-atom forces for a system interacting via the Lennard-Jones potential:

$$
U(r) = 4\varepsilon \left[ \left(\frac{\sigma}{r}\right)^{12} - \left(\frac{\sigma}{r}\right)^{6} \right], \quad r \leq r_{\rm cut}
$$

Parameters: $\varepsilon = 1.0$, $\sigma = 1.0$, $r_{\rm cut} = 5.0$ (hard cutoff).

Forces are Cartesian ($\mathbf{F}_i = -\partial U / \partial \mathbf{r}_i$).

**Verification:**
Validate your forces using numerical finite differences. The perturbation $\delta$ is applied in real (Cartesian) space:

$$
F\_{i,\alpha} \approx -\frac{U(\mathbf{r} + \delta \hat{e}\_{i,\alpha}) - U(\mathbf{r} - \delta \hat{e}\_{i,\alpha})}{2\delta}, \quad \delta = 10^{-5}
$$

Report the maximum absolute error across all atoms and components.

### Task 2 Resource Analysis of an Inference Pipeline on GPU

Please answer Tasks 2-1 and 2-2 in approximately 1 to 3 A4 pages and submit as a PDF file named `report.pdf`.

Below is an inference pipeline of a neural network that takes atomic coordinates and species as input, and outputs the total energy of the system (a collection of atoms) and the forces acting on each atom.
This model represents interatomic interactions as a graph and updates atomic feature vectors by repeatedly aggregating information between neighboring atoms.
Here, "graph" refers to a data structure where each atom is a node and relationships between neighboring atoms are edges.

**Input**
- `positions[N, 3]` -- 3D coordinates of N atoms
- `atomic_numbers[N]` -- Atomic number of each atom (e.g., hydrogen=1, carbon=6, oxygen=8)
- $r_{\rm cut}$ -- Cutoff radius (only atom pairs within this distance are considered to interact)

**Hyperparameters**
- $k \approx 200$ -- Average number of neighbors within the cutoff radius
- $D = 256$ -- Dimension of feature vectors
- $K = 64$ -- Number of radial basis functions (dimension of distance embedding)
- $L = 4$ -- Number of iterations in Step 3

**Model components**
- Embedding table -- A table storing a $D$-dimensional feature vector for each element type
- `MLP` -- Fully connected layers with one hidden layer of hidden dimension $D$ (consisting of 2 weight matrices; input/output dimensions are specified in each Step)
- $\mu[K], \sigma[K]$ -- Fixed parameters of Gaussian functions used for distance transformation

```
Step 1: Neighbor list construction
  Compute pairwise distances between all atoms using positions, and enumerate atom pairs (i, j) (i != j) whose distance is within r_cut.
  Pairs (i, j) and (j, i) are treated as separate edges (directed graph).
  This results in E ≈ kN edge (atom pair) indices.
  In this problem, assume this computation is performed on the CPU, and the indices are transferred to the GPU.

Step 2: Feature initialization
  Using the indices obtained in Step 1, compute the distance vector for each edge
  r_ij[E, 3] = positions[j] - positions[i] on the GPU.
  Retrieve the vector corresponding to each atom's atomic number from the embedding table to obtain h[N, D].
  For each edge's interatomic distance d = norm(r_ij), apply K Gaussian functions
  e[k] = exp(-(d - mu[k])**2 / (2 * sigma[k]**2))
  to obtain a K-dimensional vector e[E, K].
  The computational cost is O(K) per edge.

Step 3: Feature update (repeated L times)
  In each layer, the following operations are performed:
  (a) For each edge (i,j), gather the features of nodes i and j (gather operation)
      → h_src[E, D], h_dst[E, D]
  (b) Concatenate the gathered features h_src, h_dst and edge features e[E, K],
      and compute per-edge features m[E, D] using an MLP (input dimension 2D+K → output dimension D)
  (c) Aggregate m arriving at each node (scatter operation: sum by destination node)
      → delta_h[N, D]
  (d) Concatenate the aggregated result delta_h with the original node features h,
      and update node features h[N, D] using an MLP (input dimension 2D → output dimension D)

Step 4: Energy and force computation
  From the final node features h[N, D], predict per-atom energies using an MLP (input dimension D → output dimension 1),
  and sum them to obtain the total energy of the system.
  Forces are computed as the negated gradient of the energy with respect to atomic coordinates,
  using automatic differentiation (autograd). This force computation requires retaining the
  computational graph of the entire forward pass (Steps 2–4) and then executing the backward pass
  to obtain the gradient with respect to positions. Therefore, note that intermediate tensors
  must be kept in memory even during inference.
```

#### Task 2-1 Resource Analysis

For each step (Steps 1–4), describe what becomes the bottleneck (e.g., CPU/GPU compute performance, memory bandwidth, host-device transfer, etc.) along with your reasoning.
Also, discuss how the overall pipeline bottleneck changes between small N (\~1,000 atoms, E ≈ 200,000) and large N (\~50,000 atoms, E ≈ 10,000,000).
You may treat D, K, L, and k as constants. A qualitative discussion is sufficient.

#### Task 2-2 Profiling and Optimization of the Inference Pipeline

You have been assigned to a project to run the inference pipeline from Task 2-1 on a GPU and improve its performance.

Discuss the following items:

- What profiling tools and techniques would you use to identify the performance bottlenecks of this pipeline? Describe specifically what each tool can measure and what information it provides.
- How would you use profiling to verify the "change in bottleneck depending on the size of N" discussed in Task 2-1?
- Based on the profiling results, propose optimization techniques for more efficient utilization of CPU/GPU/memory. For each technique, describe the expected benefits and trade-offs.
