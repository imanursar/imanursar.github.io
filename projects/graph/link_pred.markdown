---
# Feel free to add content and custom Front Matter to this file.
# To modify the layout, see https://jekyllrb.com/docs/themes/#overriding-theme-defaults

layout: default
title: Graph Link Prediction - Identifying Potential Relationships Between Entities
parent: Knowledge Graphs
permalink: /graphs/link_pred/
nav_order: 105
---

# Graph Link Prediction - Identifying Potential Relationships Between Entities

link prediction
{: .badge .badge-pill .badge-primary }
graph
{: .badge .badge-pill .badge-secondary }
preferential attachment
{: .badge .badge-pill .badge-info }

* Do not remove this line (it will not be displayed)
{:toc}

# Overview
  A graph database represents entities through nodes and their connections through relationships. However, an existing graph does not always contain every possible relationship. Some connections may be missing, while others may form as the network develops.

  Link Prediction addresses this problem by analyzing existing network connections and identifying pairs of nodes that may have a relationship, This technique estimates whether a relationship may exist between two nodes that are not currently connected. The method uses the existing network structure to identify potential relationships. It examines how nodes connect to other nodes and uses these patterns to calculate a score for each candidate pair.

# Approachs
  There are two main approaches:
  1. **Topological Link Prediction**: Uses the graph structure, such as node degrees, common neighbors, and shared connections, to calculate a link prediction score.
  2. **Machine Learning-Based Link Prediction**: Uses extracted graph features and node properties to train a model that predicts the likelihood of a relationship.

  The main difference is the information used to make predictions. Topological methods rely on predefined mathematical rules. Machine learning methods learn patterns from historical relationships and selected features.

# Topological Link Prediction
  Topological Link Prediction uses the existing connections between nodes to estimate potential relationships. It does not require a labeled training dataset or a trained machine learning model. The algorithm calculates a score for a pair of nodes. A higher score indicates a stronger structural basis for a potential connection.

  Example topological link prediction functions, including: Preferential Attachment, Adamic Adar, Common Neighbors, Resource Allocation, Same Community, and Total Neighbors.

## Preferential Attachment
  Preferential Attachment is based on the principle that nodes with more existing connections are more likely to receive new connections. This principle is often described as *the rich get richer*. In a network, highly connected nodes have a greater chance of forming additional relationships.

  The algorithm calculates a score using the product of the degrees of two nodes.
  
  $ PA(u,v)=deg(u)\times deg(v) $

  Where:
  - $PA(u,v)$: Preferential Attachment score.
  - $deg(u)$: Number of connections of node $u$.
  - $deg(v)$: Number of connections of node $v$.
### Example:
  Consider two candidate relationships:

  | Candidate pair | Degree of node A | Degree of node B | Score |
  | -------------- | ---------------- | ---------------- | ----- |
  | A – B          | 10               | 8                | 80    |
  | C – D          | 4                | 3                | 12    |

  The first pair receives a higher score because both nodes have more existing connections. This method is `useful when the network follows a growth pattern in which highly connected entities tend to attract more connections`.
### Example applications:
  - Identify potential collaborations between highly connected organizations.
  - Recommend connections between users in a social network.
  - Identify potential relationships between infrastructure components.
  - Discover possible dependencies between highly connected systems.

  However, a high score does not confirm that a relationship will form. Preferential Attachment only measures the likelihood suggested by node connectivity. It does not consider the meaning of the relationship or the attributes of the nodes.

## Adamic Adar
  Adamic Adar estimates the closeness of two nodes based on their common neighbors. Unlike Preferential Attachment, it gives more weight to shared neighbors that have fewer connections. The underlying idea is that sharing a connection with a less-connected node can provide stronger evidence of similarity than sharing a connection with a highly connected node.

  The formula is:
  $ AA(u,v)= \sum_{z\in N(u)\cap N(v)} \frac{1}{\log(deg(z))}$

  Where:
  - $AA(u,v)$: Adamic Adar score.
  - $N(u)$: Neighbors of node $u$.
  - $N(v)$: Neighbors of node $v$.
  - $deg(z)$: Degree of a common neighbor.
### Example
  Consider two organizations that work with several of the same projects. One shared project connects only a few organizations, while another is connected to many organizations. Adamic Adar assigns more weight to the less-connected shared project. This helps distinguish specific shared connections from common connections that appear throughout the network.
### Example applications:
  - Identify organizations with similar project portfolios.
  - Recommend potential collaborations based on shared partners.
  - Discover relationships between people who share specialized skills or projects.
  - Identify potential connections between datasets through shared domains or platforms.

  This algorithm is useful when shared connections provide evidence of a relationship, especially when common neighbors have different levels of connectivity.

## Comparing topological algorithms
  Preferential Attachment and Adamic Adar use different assumptions to estimate potential relationships.

  | Comparison                | Preferential Attachment                                      | Adamic Adar                                             |
  | ------------------------- | ------------------------------------------------------------ | ------------------------------------------------------- |
  | Main principle            | Highly connected nodes attract more connections              | Shared neighbors indicate closeness                     |
  | Main input                | Node degrees                                                 | Common neighbors and their degrees                      |
  | Shared neighbors required | No                                                           | Yes                                                     |
  | High-degree nodes         | Increase the score                                           | Reduce the contribution of a shared neighbor            |
  | Main use                  | Identify potential connections around highly connected nodes | Identify potential connections through shared neighbors |

  The choice depends on the structure of the network and the relationship being investigated. 
  - Preferential Attachment is useful when network growth depends on existing connectivity. 
  - Adamic Adar is more suitable when shared neighbors provide meaningful evidence of a relationship. 
  - Neither algorithm learns from historical relationship labels. Each applies a predefined mathematical rule to the existing graph.

# Topological Link Prediction vs. Machine Learning
  Both approaches can identify potential relationships, but they solve the problem in different ways.

  | Evaluation aspect | Topological algorithms                          | Machine learning                                   |
  | ----------------- | ----------------------------------------------- | -------------------------------------------------- |
  | Input             | Graph topology                                  | Graph topology and node attributes                 |
  | Training data     | Not required                                    | Required                                           |
  | Method            | Predefined mathematical formula                 | Learned patterns from historical examples          |
  | Output            | Structural similarity or link score             | Predicted probability or classification score      |
  | Interpretability  | Direct mathematical interpretation              | Depends on the model and feature explanation       |
  | Complexity        | Usually lower                                   | Depends on feature extraction and model complexity |
  | Adaptability      | Limited to the selected formula                 | Can learn more complex patterns                    |
  | Data requirements | Existing graph connections                      | Labeled positive and negative examples             |
  | Best use          | Initial link scoring and structural exploration | Relationship prediction using multiple features    |

  The main difference between these approaches is **how they determine whether a relationship is likely to exist**.

  The two approaches can also work together. Topological scores can serve as input features for a machine learning model, allowing the model to combine network structure with other entity characteristics.

# When should use topological algorithms
  - The graph contains enough connections to reveal meaningful structural patterns.
  - Historical relationship labels are not available.
  - You need a simple baseline for link prediction.
  - You want to identify candidate relationships based on network structure.
  - You need a direct explanation of why a pair receives a high score.

# Analytical Applications
  - **Relationship discovery**: Identify potential connections that are not yet represented in the graph.
  - **Recommendation systems**: Recommend people, organizations, projects, or resources based on existing network patterns.
  - **Organizational analysis**: Identify potential collaboration opportunities between teams or individuals.
  - **Infrastructure dependency analysis**: Investigate possible connections between infrastructure components.
  - **Knowledge graph enrichment**: Identify candidate relationships for further validation and graph expansion.

# Technical Considerations
  The quality of link prediction depends on the completeness and structure of the graph. Topological scores reflect existing connectivity patterns and do not confirm that a relationship exists.

  Machine learning models also require careful dataset preparation. Negative sampling, class imbalance, and data leakage can affect the evaluation results. Training and testing should reflect the intended prediction scenario, preferably using temporal separation when predicting future relationships.

  Predicted relationships should be treated as candidates for validation rather than confirmed connections.


# The Code
  Assuming the Neo4j dataset is active and able to called by python library. By calling `gds.topological_link_pred`, we could calculate topological link score for both nodes.

## Generate projection
  ```python
  target = "station"
  relation = "track"

  with driver.session(database=NEO4J_DATABASE) as session:
      gds.project_graph(session, target, relation, GRAPH_NAME)
  ```

## topological link

  ```python
  target_nodes = ["station", "station"]
  node_name = ['Rhymney', 'Baglan']
  relation_name = 'track'

  result = gds.topological_link_pred([URI, NEO4J_DATABASE, USERNAME, PASSWORD], 
  types= "preferential_attachment", target_nodes=target_nodes, node_name=node_name, 
  relation_name=relation_name)
  ```

  This function requires the following parameters:
  - **connector_params** (`list`):    [URI, NEO4J_DATABASE, USERNAME, PASSWORD]
  - **types** (`string`):             ["preferential_attachment", "adamic_adar",  "common_neighbors"]
  - **target_nodes** (`string`):      name of node label's
  - **node_name** (`list`):           list of the nodes, contains only 2 nodes for source and target node.
  - **relation_name** (`string`):     Specifies the relationship type to use for finding neighbors.

## output

  with params below, we got:

  ```python
  target_nodes = ["station", "station"]
  node_name = ['Rhymney', 'Baglan']
  relation_name = 'track'
  ```

  ```
  preferential attachment Score between Rhymney - Baglan: 8.0

  adamic adar Score between Kentish Town - Farringdon: 0.48089834696298783

  common neighbors Score between Kentish Town - Farringdon: 1.0
  ```




























