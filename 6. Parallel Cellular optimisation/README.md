# Parallel Cellular Optimisation
## Problem statement  


Software-defined networking (SDN) is the fastest growing and most widely deployed network infrastructure due to its adaptability to new networking technologies and intelligent applications. SDN simplifies network management and control by separating the control plane from the data plane. The SDN controller performs the routing process using the traditional shortest path approach to obtain end-to-end paths. This process usually does not consider the nodes’ capacity and may cause network congestion and delays, affecting flow performance. Therefore, we evaluate the most conventional routing criteria in the SDN scenario based on Dijkstra’s algorithm and compare the found paths with our proposal based on a cellular genetic algorithm for multi-objective optimization (MOCell). We compare our proposal with another multi-objective evolutionary algorithm based on decomposition (MOEA/D) for benchmark purposes. We evaluate various network parameters such as bandwidth, delay, and packet loss to find the optimal end-to-end path. We consider a large-scale inter-domain SDN scenario. The simulation results show that our proposed method can improve the performance of data streams with TCP traffic by up to 54% over the traditional routing method of the shortest path and by 33% for the highest bandwidth path. When transmitting a constant data stream using the UDP protocol, the throughput of the MOCell method is more than 1.65% and 9.77% for the respective paths.  

```py
import networkx as nx
import random
import matplotlib.pyplot as plt

# Initialize a random graph representing an inter-domain SDN network
def create_sdn_network(num_nodes=20, seed=42):
    random.seed(seed)
    G = nx.erdos_renyi_graph(n=num_nodes, p=0.25, seed=seed, directed=True)
    
    # Ensure the graph is weakly connected
    if not nx.is_weakly_connected(G):
        G = nx.erdos_renyi_graph(n=num_nodes, p=0.4, seed=seed, directed=True)
        
    for (u, v) in G.edges():
        G.edges[u, v]['bandwidth'] = random.randint(10, 100)  # Mbps
        G.edges[u, v]['delay'] = random.uniform(1.0, 15.0)     # ms
        G.edges[u, v]['packet_loss'] = random.uniform(0.0, 0.05) # %
        
    return G

G_sdn = create_sdn_network()
print(f"Created SDN network with {G_sdn.number_of_nodes()} nodes and {G_sdn.number_of_edges()} links.")
```
```py
import networkx as nx

def evaluate_path(G, path):
    """
    Evaluates a given network path based on three metrics:
    - Bottleneck Bandwidth (Min of bandwidth along path)
    - Cumulative Delay (Sum of delays along path)
    - Packet Loss Probability (1 - product of delivery rates)
    """
    if not path or len(path) < 2:
        return 0, float('inf'), 1.0

    bottleneck_bw = float('inf')
    total_delay = 0.0
    survival_rate = 1.0

    for i in range(len(path) - 1):
        u, v = path[i], path[i+1]
        edge_data = G[u][v]

        bottleneck_bw = min(bottleneck_bw, edge_data['bandwidth'])
        total_delay += edge_data['delay']
        survival_rate *= (1.0 - edge_data['packet_loss'])

    packet_loss = 1.0 - survival_rate
    return bottleneck_bw, total_delay, packet_loss

try:
    path = nx.shortest_path(G_sdn, source=0, target=15)
    bw, delay, loss = evaluate_path(G_sdn, path)
    print(f"Dijkstra Path (Hops): {path}")
    print(f"Bandwidth: {bw} Mbps, Delay: {delay:.2f} ms, Packet Loss: {loss*100:.2f}%")
except NameError:
    print("G_sdn is not initialized. Please make sure to execute the setup cell first.")
```


<img width="496" height="47" alt="image" src="https://github.com/user-attachments/assets/bb6ef30b-c23a-4f6c-a027-f3ea1a3afa29" />
<img width="621" height="71" alt="image" src="https://github.com/user-attachments/assets/e38a14cf-ba56-4ed5-8b65-92380fb6ca3a" />
