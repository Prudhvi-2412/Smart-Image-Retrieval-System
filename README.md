
# Smart Image Retrieval System
### Visual Search Optimization using PyTorch & K-Means

A scalable **visual search engine** that retrieves visually similar images from large datasets using **deep learning embeddings and intelligent indexing techniques**.

The system combines **ResNet50 feature extraction, K-Means clustering, and graph traversal search** to achieve **fast and efficient image retrieval**.

---

# 📌 Problem Statement

Searching for visually similar images in very large datasets is computationally expensive.

Traditional approaches compare **every query image with every stored image**, which becomes extremely slow as the dataset grows.

### Challenges
- Large image datasets (40K+ images)
- High-dimensional feature vectors
- Real-time search requirement
- Computational efficiency

---

# 🚀 Solution Overview

Our system uses a **hybrid retrieval architecture** combining deep learning and clustering techniques.

### Architecture

1. **Feature Extraction**  
Images are converted into numerical embeddings using a deep learning model.

2. **Intelligent Indexing (CGHS)**  
Embeddings are grouped into clusters and organized in a graph structure.

3. **Optimized Search**  
A graph traversal algorithm searches only relevant clusters instead of the entire dataset.

---

# 🧠 Core Technologies

| Technology | Purpose |
|---|---|
| PyTorch | Deep learning framework |
| ResNet50 | Feature extraction model |
| Scikit-Learn | K-Means clustering |
| Cosine Similarity | Image similarity measurement |
| Graph Traversal | Efficient cluster navigation |

---

# Phase 1: Feature Extraction

### Model Used
**ResNet50** (Pretrained on ImageNet)

### Modifications
- Removed the final classification layer (`model.fc`)
- Replaced with **Identity Layer**
- Converts the model into a **feature encoder**

### Process

1. Input image resized to **224 × 224**
2. Passed through modified **ResNet50**
3. Output → **2048 dimensional feature vector**

### L2 Normalization

All feature vectors are normalized using **L2 normalization**.

This ensures similarity comparisons focus on **vector direction rather than magnitude**, allowing accurate **Cosine Similarity measurements**.

---

# Phase 2: Inverted Indexing

Directly comparing a query image with **44,000+ images** is inefficient.

Instead, we apply **clustering and indexing techniques**.

## 1. Clustering (K-Means)

- Dataset: **44,441 images**
- Clusters created: **100**

Each cluster represents a **region of visually similar images**.

---

## 2. Graph Construction

Each cluster becomes a **node in a graph**.

Every cluster stores connections to its **Top 6 nearest clusters**, creating a **navigable cluster network**.

---

## 3. Inverted Index

A mapping is created:

Cluster ID → List of Image IDs

This allows the system to quickly retrieve images belonging to a cluster.

---

# Phase 3: Search Workflow

### Step 1: Vectorize Query
The query image is passed through **ResNet50** to generate a **2048-dimensional embedding**.

### Step 2: Identify Entry Cluster
The system finds the **nearest cluster centroid** to the query vector.

### Step 3: Graph Traversal
The algorithm explores:
- The closest cluster
- Its **top 6 neighbors**

Usually **~3 clusters** are sufficient for accurate retrieval.

### Step 4: Candidate Selection
Only images inside these clusters are retrieved.

### Step 5: Refined Ranking
Cosine similarity is computed only among candidate images to rank results.

---

# 📊 Performance Metrics

| Metric | Value |
|---|---|
| Average Search Time | **0.14 seconds** |
| Images Scanned | **~1,300** |
| Total Dataset | **44,441 images** |
| Workload Reduction | **97%** |
| Similarity Score | **0.6 – 0.7 cosine similarity** |

This enables **near real-time visual search**.

---

# 🔮 Future Improvements

### Persistence Layer
Store the **K-Means index and graph structure** on disk to avoid recomputation.

### Large Scale Integration
Integrate **FAISS (Facebook AI Similarity Search)** for datasets with **millions of images**.

### Edge Optimization
Replace **ResNet50** with lightweight models such as:
- MobileNet
- EfficientNet

This improves **CPU performance on edge devices**.

### Code Portability
Remove hardcoded paths and improve **cross-environment deployment support**.

---

# ✅ Conclusion

### Scalable Visual Search Achieved
A performant system capable of handling **large-scale image datasets efficiently**.

### Hybrid Search Advantage
The **Cluster Graph Hybrid Search (CGHS)** approach significantly improves search performance compared to brute-force methods.

### Optimization Ready
The architecture is robust and ready for **future scalability and improvements**.

---

# 🙏 Acknowledgement

Thanks for exploring this project!
