# FedKAN Plan and Timeline

Supervisor: Dr. Sukhjit Singh Sehra. Student: Ayuub Hagi. Code: branch [`phase2/flower-taylor-kan`](https://github.com/SabudhFoundation/passion-project-federated-learning/tree/phase2/flower-taylor-kan).

**Goal:** reduce the number of parameters shared between clients without compromising accuracy or the federated setting, so the model can later be quantized and run on smaller devices.

**Base papers:** the traffic-aware federated LLM paper and the Ceres paper, used for comparison and for structuring the write-up.

## Week 1 (Nov 9 to 15): Metrics and parameter reduction
- [ ] Report MAE, RMSE and MAPE, broken down by forecast step (15 to 75 minutes ahead)
- [ ] Parameter count and communication cost per round for each head
- [ ] Taylor order ablation (orders 1, 2 and 3) and smaller head sizes
- [ ] First 8-bit quantization check on the Taylor-KAN head
- [ ] Read both base papers

## Week 2 (Nov 16 to 22): Client-adaptive aggregator and asynchronous updates
- [ ] Write out the Ceres aggregator's mathematics, then implement it
- [ ] Connect the buffered asynchronous strategy to the real runs with the Taylor-KAN head

## Week 3 (Nov 23 to 29): Aggregator comparison
- [ ] FedAvg, the Ceres aggregator and other standard aggregators, each with multiple seeds
- [ ] Scale to all 9 LargeST districts on CCDB

## Weeks 4 and 5 (Nov 30 to Dec 13): Multiple datasets and baselines
- [ ] Add at least two more datasets used in the base papers
- [ ] Compare against the base paper baselines with the same metrics

## Week 6 (Dec 14 to 20): Full draft
- [ ] Two main tables: accuracy against the baselines, and parameter count at comparable accuracy
- [ ] Send the full draft to Dr. Sehra for edits

Each method's mathematics is written out as in the papers while it is implemented, so it can go straight into the paper.

## Results so far
Three-way head comparison, 4 districts (3, 5, 6, 10), FedAvg, 15-minute data, 5 rounds, validation split:

| Head | Head params | MAE | RMSE | R² | Training time (min) |
| --- | --- | --- | --- | --- | --- |
| FC | 4,485 | 40.59 | 62.78 | 0.665 | 27.8 |
| Taylor-KAN | 17,792 | 40.51 | 62.82 | 0.664 | 28.6 |
| B-spline KAN | 52,992 | 41.15 | 63.05 | 0.662 | 41.7 |
