# Phase 17: Graph Machine Learning
### Security is graph-shaped and the rest of this roadmap ignored it

**Effort:** 10 to 14 hours
**Output:** An attack path ranker and a lateral movement detector built on graph features
**Spine contribution:** the attack path module of the capstone

---

> **The problem.** A tool reports 400 attack paths from a compromised workstation to domain admin. Reading them takes a week and fixing 400 things is not a plan. The useful question is not which paths exist but which three permissions, if removed, break most of them. That is a graph question, and no tabular model will answer it.

## 1. Why graphs

Almost everything in security is a relationship, not a row.

- A user has sessions on hosts, hosts talk to hosts, users belong to groups, groups have rights on objects
- A process spawns a process, which opens a file, which was written by a download
- An IP resolves to a domain, registered by an email, used by other domains

**Tabular models see rows and lose the structure.** "This login is unusual" is weaker than "this login completes a path from a contractor account to a domain admin in three hops".

---

## 2. The graph vocabulary

| Term | Meaning | Security use |
|---|---|---|
| **Node** | An entity | User, host, process, file, IP |
| **Edge** | A relationship | AdminTo, MemberOf, HasSession, ConnectedTo |
| **Directed** | Edges have direction | A can admin B, not the reverse |
| **Degree** | Number of edges on a node | A host talking to 400 others is interesting |
| **Centrality** | How structurally important a node is | Which account, if compromised, reaches most things |
| **Shortest path** | Fewest hops between two nodes | The attack path |
| **Community** | Densely connected cluster | Network segments, team boundaries |
| **Subgraph** | A slice | The blast radius of one account |

### The centrality measures worth knowing

- **Degree:** how many direct connections. Finds hubs
- **Betweenness:** how often this node sits on shortest paths between others. **Finds chokepoints, which are the nodes worth defending**
- **PageRank:** importance weighted by the importance of neighbours. Finds accounts that matter because important things depend on them
- **Closeness:** average distance to everything else. Finds good staging positions

**Betweenness is the one that produces the best defensive recommendation**, because removing a high-betweenness edge breaks many paths at once.

---

## 3. Lab 17.1: Build the graph

```python
# pip install networkx neo4j
import networkx as nx

G = nx.DiGraph()
G.add_edge("contractor@corp", "WKSTN-114", type="HasSession")
G.add_edge("WKSTN-114", "svc_backup@corp", type="HasCachedCred")
G.add_edge("svc_backup@corp", "BACKUP-ADMINS", type="MemberOf")
G.add_edge("BACKUP-ADMINS", "DC-01", type="AdminTo")

paths = list(nx.all_simple_paths(G, "contractor@corp", "DC-01", cutoff=6))
bet = nx.betweenness_centrality(G)
```

For real scale, use Neo4j Community Edition (GPLv3) or Memgraph Community with BloodHound CE data. If the copyleft licence is awkward for you, NetworkX plus Parquet handles graphs well past the size you need here.

```cypher
// the chokepoint query: which single edge breaks the most paths
MATCH p = shortestPath((u:User {owned:true})-[*1..6]->(g:Group {name:'DOMAIN ADMINS@LAB.LOCAL'}))
UNWIND relationships(p) AS r
RETURN type(r), startNode(r).name, endNode(r).name, count(*) AS paths_through
ORDER BY paths_through DESC LIMIT 10
```

**That query is worth more to a client than the path list**, because it converts "you have 400 attack paths" into "remove these three permissions and 280 of them disappear".

---

## 4. Graph features for ordinary models

You do not need a graph neural network to benefit. **Compute graph features and feed them to the gradient boosting model from Phase 2.** This is the highest return per hour in this phase.

```python
def graph_features(G, node):
    return {
        "degree_in":      G.in_degree(node),
        "degree_out":     G.out_degree(node),
        "betweenness":    betweenness[node],
        "pagerank":       pagerank[node],
        "clustering":     nx.clustering(G.to_undirected(), node),
        "hops_to_da":     shortest_hops(G, node, "DOMAIN ADMINS"),
        "n_paths_to_da":  count_paths(G, node, "DOMAIN ADMINS", cutoff=6),
        "community_id":   communities[node],
        "cross_community_edges": cross_edges(G, node, communities),
    }
```

**`cross_community_edges` is often the best single feature for lateral movement.** Normal activity stays within a segment. An account suddenly bridging two communities is the shape of lateral movement, and no tabular feature captures it.

**Lab 17.2:** take the Project 4 features, add these nine, retrain, and measure the lift with Phase 13 method. Report the delta.

---

## 5. Graph neural networks, briefly and honestly

A GNN learns node representations by repeatedly aggregating information from neighbours. After k rounds, each node's vector encodes its k-hop neighbourhood.

```python
# pip install torch-geometric
import torch.nn.functional as F
from torch_geometric.nn import SAGEConv

class GraphSAGE(torch.nn.Module):
    def __init__(self, in_dim, hidden, out_dim):
        super().__init__()
        self.c1 = SAGEConv(in_dim, hidden)
        self.c2 = SAGEConv(hidden, out_dim)
    def forward(self, x, edge_index):
        x = F.relu(self.c1(x, edge_index))
        x = F.dropout(x, p=0.3, training=self.training)
        return self.c2(x, edge_index)
```

**GraphSAGE over GCN for security**, because it supports inductive inference: it can score nodes it never saw in training, which matters when hosts and accounts appear daily.

**The honest assessment, and say this in interviews:** on most security graph problems, **hand-engineered graph features plus gradient boosting beats a GNN**, for the same reason as Phase 2. GNNs win when the graph is huge, the structure is subtle, and you have a lot of labelled data. That is rare in security. **Know what a GNN is, reach for graph features first.**

**Lab 17.3:** build both on the same data. Compare accuracy, training time, and explainability. **Expect the simpler approach to win, and report it.**

---

## 6. Where this applies

| Problem | Graph approach |
|---|---|
| Attack path prioritisation | Shortest paths plus betweenness on the AD graph |
| Lateral movement detection | Cross-community edges, path length anomalies |
| Blast radius | Reachable subgraph from a compromised node |
| Infrastructure pivoting | Domain, IP, registrant graph, connected components |
| Supply chain exposure | Dependency graph reachability |
| Insider risk | Access graph changes over time |
| Alert correlation | Entities as nodes, alerts as edges, cluster into incidents |

**That last row connects to Project 4.** Correlating alerts into incidents is a connected-components problem on an entity graph, and it is usually better than time-window correlation because attacks are not conveniently bounded in time.

---

## 7. Interview angle

**"How would you prioritise 400 BloodHound attack paths?"**
Rank by path length, privilege gained, and exploitability of each edge. Then compute betweenness to find the chokepoints. **The deliverable is not the ranked list, it is the three edges that break the most paths.**

**"When would you use a graph neural network?"**
Large graph, subtle structural signal, plenty of labels. Otherwise graph features plus gradient boosting, which is faster, explainable, and usually as accurate. Then cite your own comparison.

**"How do you detect lateral movement?"**
Build the access graph, compute community structure, and alert on accounts that begin bridging communities they historically did not, combined with path-length anomalies.

---

## Problems you will hit

| Symptom | Likely cause | What to do |
|---|---|---|
| The same host appears as three unconnected nodes | Entity resolution not done | Hostname, FQDN and IP must resolve to one asset, or the graph is useless |
| Path queries never finish | No hop limit on a dense graph | Cap at five or six hops. Beyond that the paths are not operationally real anyway |
| The GNN barely beats the gradient boosting model | Usually what happens | Report it. Graph features plus trees is the practical answer most of the time |
| Betweenness takes hours to compute | Exact calculation on a large graph | Use approximate betweenness with sampling |
| New hosts cannot be scored | You used a transductive model | GraphSAGE or similar. Estates change daily |

## 8. Checkpoint

1. Why does a tabular model lose information that a graph keeps?
2. Define degree, betweenness and PageRank centrality, with a security use for each.
3. Which centrality produces the best defensive recommendation and why?
4. What is `cross_community_edges` detecting and why does it work for lateral movement?
5. Why GraphSAGE rather than GCN for an environment with new hosts daily?
6. When do GNNs beat graph features plus gradient boosting, and is that common in security?
7. How is alert correlation a graph problem, and why is that better than time windows?
8. A client has 400 attack paths. What do you actually deliver?

Next: `18-time-series.md`
