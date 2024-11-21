# Galaxy Programming Language Overview

The **Galaxy programming language** is structured around interconnected nodes, forming a galaxy-like network where each node can perform tasks, connect to others, and evolve dynamically. The use of the **Golden Ratio (PHI)** for node placement and connection weight adjustments provides a natural, adaptive system for modeling complex structures such as neural networks or distributed systems. The language’s core features—node creation, connection management, data propagation, and weight adjustment—allow for powerful system modeling and simulation, with potential applications in **artificial intelligence**, **machine learning**, and more.

## Galaxy Language Structure and Code Overview

### Overview
The **Galaxy programming language** is inspired by the structure of galaxies, utilizing interconnected nodes, hierarchical layers, and natural mathematical patterns like the **Golden Ratio (PHI)** and **Fibonacci sequences**. It is designed to model complex, adaptive systems that can evolve dynamically. The system enables nodes to represent entities, each with their own behaviors, data, and interconnections, mimicking the growth and evolution of a galaxy.

### Key Components
The **Galaxy language** is based on modular building blocks, with each block (or node) connected to others, forming a network or "galaxy" of interdependent elements.

#### Core Components

- **PHI (Golden Ratio):** A constant used to define natural proportions, distances, and angles, crucial for spiraling node layouts.
- **MAX_CONNECTIONS:** A limit to the number of connections each node can have, preventing excessive complexity or infinite loops.

### Node Structure: `GalacticNode`
Each node in the galaxy is represented by the `GalacticNode` class. These nodes form the core of the galaxy's hierarchical structure and can interact with other nodes through connections.

#### Attributes of `GalacticNode`:
- **id:** A unique identifier for each node.
- **activation_value:** Used for system processes, such as AI activation or signal propagation.
- **data:** A pointer for storing custom data (e.g., node position, attributes).
- **links:** A list of connections (other nodes) to which the node is linked.
- **link_count:** The number of active connections the node has.
- **process:** A function that defines how the node behaves when processed (e.g., AI logic, propagation).

#### Functions of `GalacticNode`:
- **`connect()`**: Establishes a connection to another node with a specific weight.
- **`processNode()`**: Executes the node's behavior, defined by its process function.
- **`adjustActivation()`**: Modifies the node's activation value, useful for machine learning algorithms.

### The `Connection` Structure:
Represents a relationship between two nodes, containing:
- **from:** The originating node.
- **to:** The destination node.
- **weight:** The weight of the connection, defining the strength or influence between nodes.

### Functions for Galaxy Operations

- **`expandGalaxySpiral()`**:  
  Expands the galaxy in a spiral pattern using the Golden Ratio (PHI) to define the angle and spacing between nodes. It creates new nodes and positions them based on Fibonacci or Golden Ratio principles.

- **`propagateData()`**:  
  Propagates data through the galaxy, starting from a given node. This function supports applications like neural networks, where data or signals spread across interconnected nodes.

- **`adjustWeights()`**:  
  Adjusts the weights of the connections between nodes, which is useful for adapting or training systems (e.g., machine learning or neural networks).

- **`calculateDistance()`**:  
  Calculates the Euclidean distance between two nodes in the galaxy, useful for spatial operations or determining the strength of relationships.

- **`calculateAngle()`**:  
  Uses the node's ID and the Golden Ratio to calculate an angle, positioning nodes in a way that maintains a natural, spiral distribution.

- **`initNode()`**:  
  Initializes a new node with an ID, optional data, and an optional process function.
