# Literature Review
## FEDERATED LEARNING FOR MOBILE KEYBOARD PREDICTION
### Problems: 
1) Prior predictions were generated with a word n-gram finite state transducer (FST)
2) Mobile keyboard models are constrained, Have limited compute, So LLM's were not feasible.
3) Limitations of LSTM

### Solutions:
1)Instead of LSTM, CIFG was used which is Coupled Input and Forget Gate(reduce the number of parameters per cell by 25%) 
2)Federated Learning was used with RNN's 
3)Used Fed Avg

Federated Learning was introduced, as this was the start it had room for a lot of improvement like better aggregation, Client Training, Client Handling etc

## A traffic-aware federated learning prediction framework with custom aggregation
### Problems:
1) FedAVG treats each client equally, but in a real environment every client is different and must have different contribution in global model based on certain features.
2) Heterogeneity of data is not considered which results in poor model generalisation 

### Solutions and New Methodologies:
1)Adaptive Traffic Aware Custom Aggregation Algorithm: This dynamic algo that extends uniform averaging, Aggregation weights are computed for each client using a score function based on client metrics. Solves Aggregation and data heterogeneity problem.
2)Traffic Informed Client Clustering: Client partitioning is done using k-means clustering. Generate meaningful clusters and provide representation of real world scenarios and embodies a unique micro-environment with varied traffic behaviour.
