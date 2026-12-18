---
# Feel free to add content and custom Front Matter to this file.
# To modify the layout, see https://jekyllrb.com/docs/themes/#overriding-theme-defaults

layout: default
title: Graph Embeddings
parent: Knowledge Graphs
permalink: /graphs/embed/
nav_order: 106
---

# Graph Embeddings: Representing Network Structure as Numerical Vectors

embeddings
{: .badge .badge-pill .badge-primary }
graph
{: .badge .badge-pill .badge-secondary }
vector
{: .badge .badge-pill .badge-info }

* Do not remove this line (it will not be displayed)
{:toc}

  <img src="/assets/images/data/graph/embedding_01.webp" alt="drawing"/>

# Overview
  Graph Embedding is a technique that converts graph nodes or relationships into numerical vectors. These vectors represent information about the graph structure, entity attributes, or both.

  A graph database stores information as nodes and relationships. This structure is useful for representing connections between entities, but many machine learning algorithms require numerical input. Graph Embedding provides a way to bridge this gap. **It converts graph information into a numerical representation that can be used by machine learning models**, similarity calculations, clustering algorithms, and other analytical methods.

## Example
  Consider an organizational knowledge graph containing:
  - Person nodes.
  - Project nodes.
  - Skill nodes.
  - Organization nodes.
  - Relationships such as `HAS_SKILL`, `PARTICIPATED_IN`, `WORKS_WITH`, and `REPORTS_TO`.

  A graph embedding algorithm can represent each person as a numerical vector based on their position and connections in the graph. Two people who work on similar projects, share skills, or have similar network connections may receive similar vector representations. The resulting vectors allow the graph to be analyzed using numerical methods rather than relying only on direct relationship queries.

# Methodology - How Graph Embedding works
  Graph Embedding generally follows three stages:
  1. **Graph representation**: Select the nodes and relationships that define the network. A graph projection defines the nodes and relationships that the embedding algorithm will process. For example, an organizational knowledge graph may contain Person, Project, and Skill nodes. The projection can include relationships such as `PARTICIPATED_IN` and `HAS_SKILL`.

  The projection creates an in-memory analytical graph. It does not create a separate permanent copy of the database. The selected relationships define the structural information available to the embedding algorithm. Changing the projection can change the resulting embeddings.

  2. **Embedding generation**: Apply an embedding algorithm to convert graph information into numerical vectors. Some algorithms by default generate a 128-dimensional vector for each eligible node and writes it to the `topologyEmbedding` property.
  
  3. **Embedding storage**: Write the generated vectors back to the graph database or store them in an external vector database. Generating an embedding is not the end of the process. The pipeline must also track when the embedding was generated and which configuration produced it. This is important when the graph changes or the embedding algorithm runs again.

  4. **Create a vector index**: For some cases, after storing the embeddings, it better to create a vector index to support similarity searches. The index organizes the stored vectors and supports nearest-neighbor searches. For example, the query can retrieve people whose graph embeddings are similar to a selected person's embedding.This enables structural similarity search without manually traversing every relationship in the graph.

  5. **Use embeddings for downstream analysis**: Once the vector index is available, the embeddings can support several analytical applications:
  - Node similarity: Find entities with similar positions or neighborhood structures.
  - Node classification: Use embeddings as input features for classification models.
  - Link prediction: Use node embeddings to represent candidate node pairs.
  - Clustering: Group entities based on their vector representations.
  - Recommendation systems: Recommend projects, skills, or organizations based on structural similarity.
  - Hybrid search: Combine graph structure, text similarity, and relationship traversal.

  Beside that workflow, we could add some information / metadata about the embedding process on the nodes with:

  | Property              | Description                                                       |
  | --------------------- | ----------------------------------------------------------------- |
  | embeddingGeneratedAt  | Date and time of the latest successful generation.                |
  | embeddingModel        | Algorithm name, such as FastRP or Node2Vec.                       |
  | embeddingModelVersion | Algorithm or model version and configuration identifier.          |
  | embeddingStatus       | Current processing status, such as PENDING, COMPLETED, or FAILED. |
  | embeddingDimension    | Number of values in the vector.                                   |

  The metadata makes it possible to identify which nodes have embeddings and when the pipeline last updated them. 

# Topological representation and numerical encoding
  A node embedding represents a node as a vector of numerical values.

  For example:

  $v_A=[0.12,\ 0.45,\ -0.31,\ 0.78,\ 0.09]$

  This vector represents node A in a five-dimensional embedding space.

  The values do not directly represent individual graph properties such as node degree, number of relationships, or shortest-path distance. Instead, they encode patterns learned or calculated from the graph structure and selected node features.

  The embedding can capture information such as:
  - Local neighborhood structure.
  - Shared network connections.
  - Similarity between nodes.
  - Structural position within the graph.
  - Node attributes, when supported by the algorithm.

  The resulting vectors can then support similarity searches and downstream machine learning tasks.

  **An important distinction**: a graph embedding does not automatically provide a complete description of a node's topology. It provides a numerical representation based on the information and configuration used during embedding generation.

# Algorithm
  The embedding algorithm determines which information is represented in the vector.

  For example:
  - **FastRP** uses graph topology and can incorporate node properties.
  - **Node2Vec** learns representations from biased random walks across the graph.
  - **GraphSAGE** learns node representations by aggregating information from neighboring nodes and can generate embeddings for previously unseen nodes.
  - **HashGNN** uses feature hashing and neighborhood aggregation to generate node representations.
  
  These algorithms do not produce interchangeable embeddings. Each has a different approach to representing the graph.

  There are several node embedding algorithms that we could use. The choice depends on graph size, node properties, network structure, and the intended downstream application.

## FastRP (Fast Random Projection)
  FastRP uses random projection and neighborhood aggregation to generate node embeddings. It combines information from the node and its surrounding neighborhoods across multiple iterations.

  It is a practical starting point for large graphs and structural similarity analysis.

## Node2Vec
  Node2Vec generates random walks through the graph and uses these walks to learn node representations. Its return and in-out parameters control the exploration of local neighborhoods and more distant network regions.

  It is useful for learning structural relationships and node similarity from network traversal patterns.

## GraphSAGE
  GraphSAGE learns an aggregation function from node features and sampled neighborhoods. It can generate embeddings for nodes that were not part of the original training graph, provided the required features and model inputs are available.

  It is useful when node attributes are important and the network changes over time.

## HashGNN
  HashGNN uses hashing techniques to encode node features and neighborhood information. It generates compact representations without relying on the same training approach as conventional neural network embedding models.

  It is useful for graph representation tasks where computational efficiency and neighborhood information are important.

# External embedding Integration
  An external embedding model can also produce numerical representations and store them in Graph database. For example, models from Hugging Face can generate embeddings from textual information associated with graph entities (**text embeddings**). This approach is useful when the objective is to represent the meaning of node properties rather than only the graph topology.

  Consider a Project node containing:
  - Project name.
  - Description.
  - Industry.
  - Technology used.
  - Project objectives.
  - Skills required.
  These properties can be combined into a text representation and passed to a sentence embedding model.

  > The model converts the text into a vector that represents its semantic content.

  A typical workflow is:
  1. Retrieve node properties from database.
  2. Prepare a text representation of each node.
  3. Generate embeddings using a Hugging Face model.
  4. Return the vectors to the application.
  5. Write the vectors to node properties.
  6. Create a vector index.
  7. Perform similarity searches.

  A text embedding does not automatically capture graph topology. To include network information, the application must also provide relevant graph context, such as neighboring entity names, relationship types, or summaries of connected nodes.

# Analytical Applications
  - **Structural similarity**: Identify nodes with similar network positions and neighborhood structures.
  - **Semantic similarity**: Retrieve entities based on the meaning of their descriptions and attributes.
  - **Node classification**: Use embeddings as numerical features for machine learning models.
  - **Link prediction**: Identify potential relationships using learned node representations.
  - **Clustering**: Group entities based on their embedding vectors.
  - Recommendation systems: Recommend related people, projects, skills, or infrastructure components.
  - **Hybrid retrieval**: Combine vector similarity with graph traversal to retrieve entities and their surrounding relationships.

# Technical Considerations
  - The quality of graph embeddings depends on the graph projection, relationship configuration, node properties, and algorithm parameters.
  - Embedding generation should be treated as a repeatable pipeline rather than a one-time operation. Changes to the graph structure or input properties may require new embeddings.
  - The pipeline must also maintain model and configuration metadata. This helps identify outdated embeddings and supports consistent results across different execution runs.
  - Vector indexes require consistent embedding dimensions and compatible similarity functions. Embeddings from different models should not be compared directly without an appropriate alignment method.
  - The resulting vectors provide a numerical representation of the graph that can support further machine learning, similarity analysis, and graph-based retrieval.

# The Code
Assuming the Neo4j dataset is active and able to called by python library. By calling `gds.embedding`, we could calculate embed value of graph topology and write it back into the nodes.

## Generate projection
  ```python
  query = """
          MATCH (s:station)
          WITH collect(s) AS stations

          UNWIND stations AS s1
          OPTIONAL MATCH (s1)-[t:track]->(s2:station)

          RETURN gds.graph.project(
              'trains', s1, s2,
              {
                  sourceNodeProperties: s1 {
                      .betweennessCentrality, .latitude, .longitude},
                  targetNodeProperties: s2 {
                      .betweennessCentrality, .latitude, .longitude},
                  relationshipProperties: t { .distance
                  }
              }
          )
      """

  G, result = gds.projection([URI, NEO4J_DATABASE, USERNAME, PASSWORD],
                  graph_name='trains', query=query)
  ```

  The output
  ```
  Graph does not exist or could not be dropped: A graph with name 'trains' does not exist in the catalog.
  graph_name='trains' node_count=2593 relationship_count=5782 project_millis=4911 configuration={'jobId': 'jid-7423b468-0a28-464a-9293-fd327d2221fb', 'inverseIndexedRelationshipTypes': [], 'logProgress': True, 'undirectedRelationshipTypes': [], 'readConcurrency': 4, 'query': ... "} query=...
  Nodes: 2593
  Relationships: 5782
  Nodes properties: {'__ALL__': ['betweennessCentrality', 'latitude', 'longitude']}
  Relationships properties: {'__ALL__': ['distance']}
  ```

## Embedding
  ```python
  result = gds.embedding(connector_params, 
                        graph_name='trains', embedding_type='fastrp', 
                        embedding_name='graph_embedding', n_dim=128, 
                        random_seed=19, epochs=10, feature_properties=[], embed_version=1.0)
  ```

  This function requires the following parameters:
  - **connector_params** (`list`):    [URI, NEO4J_DATABASE, USERNAME, PASSWORD]
  - **graph_name** (`string`):        name of graph projection
  - **embedding_type** (`string`):    [fastrp, node2vec, graphsage, hashgnn]
  - **embedding_name** (`string`):    name of embedding
  - **n_dim** (`int`):                number of dimension of embedding
  - **random_seed** (`int`):          seed of random value
  - **epochs** (`int`):               number epoch for iteration
  - **feature_properties** (`list`):  list of properties / attributes that will including in embedding
  - **embed_version** (`float`):      number of embedding version

### output
  ```
      nodePropertiesWritten
  0                   2593
  add    updated_nodes
  0           2593 metadata
  ```

  <img src="/assets/images/data/graph/embedding_01.webp" alt="drawing"/>

## Indexing
  ```python
  result = gds.generate_index([URI, NEO4J_DATABASE, USERNAME, PASSWORD], 
                index_name="station_graph_vector_idx", 
                entity_type="NODE", entity_label="station", 
                embedding_property="graph_embedding", 
                dimensions=128, similarity_function="cosine")
  ```

### output
  ```
  {'index_name': 'station_graph_vector_idx',
  'state': 'POPULATING',
  'entity_type': 'NODE',
  'labels_or_types': ['station'],
  'properties': ['graph_embedding'],
  'options': {'indexConfig': {'vector.dimensions': 128,
    'vector.default_search_expansion_factor': 3.0,
    'vector.hnsw.m': 16,
    'vector.quantization.type': 'BINARY',
    'vector.similarity_function': 'COSINE',
    'vector.hnsw.ef_construction': 100},
    'indexProvider': 'vector-2026.08'}}
  ```

