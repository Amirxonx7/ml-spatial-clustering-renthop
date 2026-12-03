<div align="center">

# 📍 Spatial Clustering & Price Regression (RentHop NYC)
### *Kuzatuvsiz o'rganish: Noldan yozilgan K-Means, DBSCAN, GMM, Ward va Narx Bashorati*

![Python](https://img.shields.io/badge/Python-3.10%2B-3776AB?style=for-the-badge&logo=python&logoColor=white)
![NumPy](https://img.shields.io/badge/NumPy-013243?style=for-the-badge&logo=numpy&logoColor=00F5D4)
![scikit-learn](https://img.shields.io/badge/scikit--learn-F7931E?style=for-the-badge&logo=scikit-learn&logoColor=white)
![Jupyter](https://img.shields.io/badge/Jupyter-F37626?style=for-the-badge&logo=jupyter&logoColor=white)

</div>

---

## 📌 Overview · Loyiha haqida

**🇬🇧 English:**  
An end-to-end clustering study on the **RentHop NYC rental listings** dataset (`36,257` training and `12,086` test rows). The project implements **Lloyd's K-Means from scratch in NumPy (`MyKMeans`)**, benchmarks four centroid initialization strategies, compares **K-Means**, **DBSCAN**, **Agglomerative Clustering (Ward)**, and **Gaussian Mixture Models (EM)**, and evaluates whether spatial vs. non-spatial cluster features improve downstream `Lasso`, `Ridge`, and `RandomForestRegressor` price prediction.

**🇺🇿 O'zbekcha:**  
Ushbu loyiha Nyu-York (RentHop) ijara e'lonlari (`36,257` train / `12,086` test) asosida klasterlash algoritmlarini chuqur tahlil qiladi: **noldan NumPy'da yozilgan `MyKMeans`**, 4 xil markaz boshlash usuli, **DBSCAN**, **Ward Agglomerative**, **Gaussian Mixture (EM)** hamda klaster belgilarini `Lasso`, `Ridge` va `RandomForestRegressor` narx modellarida qo'llash tajribalari.

---

## 🧪 Key Experiments & Findings · Asosiy natijalar

### 1. From-Scratch `MyKMeans` (`n_init=10`) vs. Centroid Seeding
Four initialization methods were implemented and benchmarked in NumPy:
- `forgy` — random data-point seeding (`inertia = 21.405`)
- `random_partition` — random cluster assignments (`inertia = 30.366`)
- `deterministic_maximin` — farthest-first seeding (`inertia = 9.341`)
- `anchored_d2` — deterministic global-mean anchor followed by $D^2$-weighted sampling (**converged in 15 iterations to `inertia = 4.353`**), matching `sklearn.cluster.KMeans` partitions closely.

### 2. Algorithm Trade-offs on 48k NYC Listings
- **K-Means:** Fast, produces balanced Voronoi neighborhood cells across Manhattan, Brooklyn, and Queens.
- **Gaussian Mixture (EM, 30 components):** Full covariance matrices capture elongated ellipses aligned with Manhattan avenues.
- **DBSCAN:** Isolates dense micro-neighborhoods and flags sparse outliers as `-1` (sensitive to `eps`, e.g., `0.002`).
- **Agglomerative Clustering (Ward):** Crisp geographic districts; $O(n^2)$ pairwise distance memory (~9 GB at 48,343 points) mitigated via reproducible `10,000`-point sampling.

### 3. Downstream Price Regression Insights
- **Spatial clusters (`latitude`, `longitude`)** inject missing neighborhood information into `Lasso`, whereas clustering `bedrooms`, `bathrooms`, and `interest_level` yields high Silhouette scores without adding predictive signal beyond the raw features.
- **One-hot encoding** cluster IDs or switching to non-linear **`RandomForestRegressor`** utilizes spatial cluster labels far more effectively than passing a single ordinal cluster integer to linear `Lasso`.

---

## 📂 Structure & Usage

```text
ml-spatial-clustering-renthop/
├── notebooks/
│   └── spatial_clustering_renthop.ipynb
├── data/                # Place RentHop train.csv / test.csv here (excluded from repo)
├── requirements.txt
├── .gitignore
└── LICENSE
```

```bash
pip install -r requirements.txt
jupyter notebook notebooks/spatial_clustering_renthop.ipynb
```

---

<p align="center">
  Author: <b>Abdumannonov Amirxon</b> (<a href="https://github.com/Amirxonx7">@Amirxonx7</a> · Telegram: <a href="https://t.me/robettal">@robettal</a>)
</p>
