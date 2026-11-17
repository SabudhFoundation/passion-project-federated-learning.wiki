# FedKAN Plan and Timeline

Supervisor: Dr. Sukhjit Singh Sehra. Student: Ayuub Hagi. Code: branch [`phase2/flower-taylor-kan`](https://github.com/SabudhFoundation/passion-project-federated-learning/tree/phase2/flower-taylor-kan).

**Goal:** reduce the number of parameters shared between clients without compromising accuracy or the federated setting, so the model can later be quantized and run on smaller devices.

**Base papers:** [FedLLM](https://arxiv.org/abs/2604.16612) (traffic-aware federated LLM) and the traffic-aware custom aggregation paper (Kaur et al., Machine Learning with Applications, 2026), used for comparison and for structuring the write-up. Reference for reporting KAN heads: [Taylor-series expanded KAN for medical imaging](https://www.sciencedirect.com/science/article/pii/S2666827026000940).

## Week 1 (Nov 9 to 15): Metrics and parameter reduction (done)
- [x] Report MAE, RMSE and MAPE, broken down by forecast step (15 to 75 minutes ahead), final scores on the test split
- [x] Parameter count and communication cost per round for each head
- [x] Taylor order ablation (orders 1, 2 and 3) and smaller head sizes (64, 32, 16)
- [x] First 8-bit quantization check on the head
- [x] Read FedLLM and the Taylor-KAN imaging paper
- [ ] Read the custom aggregation paper (moved to week 2)

## Week 2 (Nov 16 to 22): Client-adaptive aggregator and asynchronous updates
- [ ] Repeat the main week 1 runs with 3 seeds (mean and standard deviation)
- [ ] Write out the custom aggregator's mathematics, then implement it
- [ ] Connect the buffered asynchronous strategy to the real runs with the Taylor-KAN head

## Week 3 (Nov 23 to 29): Aggregator comparison
- [ ] FedAvg, the custom aggregator and other standard aggregators, each with multiple seeds
- [ ] Scale to all 9 LargeST districts on CCDB

## Weeks 4 and 5 (Nov 30 to Dec 13): Multiple datasets and baselines
- [ ] Add at least two more datasets used in the base papers
- [ ] Compare against the base paper baselines with the same metrics

## Week 6 (Dec 14 to 20): Full draft
- [ ] Two main tables: accuracy against the baselines, and parameter count at comparable accuracy
- [ ] Send the full draft to Dr. Sehra for edits

Each method's mathematics is written out as in the papers while it is implemented, so it can go straight into the paper.

## Week 1 results
FedAvg over 4 districts (3, 5, 6, 10), 15-minute data, 12 steps in, 5 steps out, 5 rounds, one seed, scored on the held-out test split. Notebook: `phase2/colab_week1_ablation.ipynb`.

| Head | Head params | Head KB (fp32 / int8) | MAE | RMSE | MAPE | R² | MAE, int8 head |
| --- | --- | --- | --- | --- | --- | --- | --- |
| Taylor order 1, width 64 | 13,376 | 52.2 / 13.1 | 39.72 | 61.83 | 40.4% | 0.666 | 39.73 |
| Taylor order 2, width 32 | 8,928 | 34.9 / 8.7 | 39.74 | 61.85 | 40.7% | 0.666 | 39.78 |
| Taylor order 2, width 16 | 4,496 | 17.6 / 4.4 | 39.83 | 61.91 | 40.8% | 0.666 | 39.86 |
| FC, width 64 | 4,485 | 17.5 / 4.4 | 39.87 | 61.93 | 42.5% | 0.666 | 39.87 |
| Taylor order 3, width 64 | 22,208 | 86.8 / 21.7 | 39.94 | 62.05 | 40.2% | 0.664 | 40.05 |
| Taylor order 2, width 64 | 17,792 | 69.5 / 17.4 | 40.03 | 62.02 | 40.3% | 0.664 | 40.13 |
| B-spline KAN, width 64 | 52,992 | 207.0 / 51.8 | 40.29 | 61.90 | 42.5% | 0.667 | 40.31 |

MAE by forecast step (test split):

| Head | 15 min | 30 min | 45 min | 60 min | 75 min |
| --- | --- | --- | --- | --- | --- |
| Taylor order 1, width 64 | 38.71 | 39.16 | 39.67 | 40.21 | 40.84 |
| Taylor order 2, width 32 | 38.69 | 39.19 | 39.71 | 40.16 | 40.93 |
| Taylor order 2, width 16 | 38.81 | 39.31 | 39.73 | 40.28 | 41.03 |
| FC, width 64 | 38.83 | 39.33 | 39.81 | 40.31 | 41.08 |
| Taylor order 3, width 64 | 38.97 | 39.50 | 39.87 | 40.38 | 41.00 |
| Taylor order 2, width 64 | 39.24 | 39.62 | 40.00 | 40.28 | 41.03 |
| B-spline KAN, width 64 | 39.23 | 39.79 | 40.29 | 40.71 | 41.43 |

**Takeaways (single seed, to be confirmed with repeats):**
- Smaller Taylor-KAN heads matched or beat larger ones; the width 16 Taylor head has 12x fewer parameters than the B-spline head and slightly lower MAE.
- Every Taylor-KAN setting had about 2 points lower MAPE than FC and B-spline.
- Rounding the head to 8 bits changed MAE by at most about 0.1; an 8-bit width 16 Taylor head is 4.4 KB versus 207 KB for the fp32 B-spline head.
- Higher Taylor orders added parameters without improving accuracy.

## Earlier result (Nov 8)
First three-way comparison, same setup, validation split: FC MAE 40.59, Taylor-KAN order 2 MAE 40.51, B-spline KAN MAE 41.15.
