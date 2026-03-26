The technical design is the description of how a feature is made, such as the systems, logic, dependencies and required components behind it, so it is clear how it is going to be implemented.

## SkillCheck Widget
* The system works with grid nodes placed on a grid of 100 units. Every node has a `map<Node, lock (int)>` it can travel to. Because there can be multiple interactors that change whether the node should be connected, a `lock (int)` is used. If the value is `0`, the nodes are connected: each lock increases the value by `1`.

<img Height="250" src="https://github.com/user-attachments/assets/45a2b8e9-af37-445e-89e2-40b94537b186" />
<img Height="250" src="https://github.com/user-attachments/assets/eae22717-48e5-48dc-b8ef-94fa53a54bbb" />
