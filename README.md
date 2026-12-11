# CS 580: Single-source personalized PageRank (Wei, Wen and Yang, ICDT 2024)

Implementation of the three-phase SSPPR algorithm with absolute error guarantees, with Forward Push, power iteration and Monte Carlo baselines.

```sh
pip install -r requirements.txt
g++ -std=c++17 -O3 -shared -fPIC kernels.cpp -o kernels.so
sha256sum -c SHA256SUMS
python validate.py                 # correctness checks against a direct solve
python analyze.py                  # figures/ and summary.json from measurements/
# Rerun from scratch (move measurements/ aside first)
for g in facebook dblp youtube stanford; do python experiments.py $g --sources 30 --eps .01 .001 .0001; done  # E1, E2, E3, E5
for g in directed regular star; do python experiments.py $g --eps .001 .0001; done                          # E4
```

| Path | Contents |
|---|---|
| `kernels.cpp` | Backward Push, random walks, Algorithm 2 (Phases II and III), Forward Push |
| `ssppr.py` | Graph preparation, Phase I, power iteration, query driver |
| `datasets.py` | Real-graph loader and synthetic generators |
| `experiments.py` | Runs E1 to E5 and writes `measurements/` |
| `analyze.py` | Builds `figures/` and `summary.json` |
| `validate.py` | Exact checks on small graphs |
| `data/` | Facebook, DBLP, YouTube, Stanford inputs (SNAP) |
| `measurements/` | One JSON per query (360 real, 26 synthetic) and `variance.json` |
