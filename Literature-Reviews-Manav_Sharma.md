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
1) Adaptive Traffic Aware Custom Aggregation Algorithm: This dynamic algo that extends uniform averaging, Aggregation weights are computed for each client using a score function based on client metrics. Solves Aggregation and data heterogeneity problem.
2) Traffic Informed Client Clustering: Client partitioning is done using k-means clustering. Generate meaningful clusters and provide representation of real world scenarios and embodies a unique micro-environment with varied traffic behaviour.
3) Multi Output Sequential model: Instead of just using LSTM we use LSTM + Attention Mechanism. It Focuses on important time steps and Improves prediction accuracy, Instead of prediction one thing model predicts 2 things 1)Traffic Flow 2)Traffic Speed over multiple time horizons.

Room for improvement: Use better dataset, Use better clustering Techniques, Add personalised model per client.

## Adaptive Segmentation Enhanced Asynchronous Federated Learning for Sustainable Intelligent Transportation Systems
### Problems:
1) FL itself is centralised, Due to which scalability becomes a huge issue.
2) Handling of heterogeneous Devices and Networks
3) High Communication Overhead (Latency)
4) Slow Convergence
5) Poor handling of Dynamic environments

### Solutions:
1) Uses Decentralised + Hierarchical FL
2) Splits clients into groups and improves scalability 
3) A meta-learning based adaptive segmentation scheme
4) Adaptive Segmentation enhanced Asynchronous Federated Learning (AS-AFL) model is proposed
5) An integrated aggregation mechanism is developed(intra-group synchronous aggregation) (inter-group asynchronous aggregation from a series of groups)

Room for improvements: Instead of static clustering, Dynamic re-clustering can be used, Personalised federated learning for each client.

## Fed-KAN: Federated Learning with Kolmogorov-Arnold Networks for Traffic Prediction
### Problems:
1) Poor ability to model complex nonlinear relationships
2) Traditional models (MLP, LSTM) have limited interpretability
3) High error in dynamic traffic prediction
4) Struggles with heterogeneous and fluctuating data
5) Limited adaptability in real-world network conditions
6) Communication inefficiencies in distributed environments

### Solutions:
1) Use KAN instead of traditional neural networks
2) Train models using Federated Learning (decentralised)
3) Each client learns local traffic patterns
4) Server aggregates models → global knowledge
5) KAN uses learnable activation functions instead of fixed ones

Room for improvement: KAN can be made more lighter, Instead of using standard aggregation attention based aggregation can be used, More personalisation can be done.