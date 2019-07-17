The Louvain community detection algorithm looks for the nodes that are more densely connected together than to the rest of the network.

[Learn the API here](https://github.com/Linkurious/linkurious.js/blob/linkurious-version/plugins/sigma.statistics.louvain)

Formally, a community detection aims to partition a graph's nodes in subsets, such that there are many edges connecting between nodes of the same sub-set compared to nodes of different sub-sets; in essence, a community has many more ties between each constituent part than with outsiders. There are numerous algorithms present in the literature for solving this problem, a complete survey can be found in [1].

The Louvain community detection algorithm, one of the popular algorithms, is presented in [2]. This algorithm separates the network in communities by optimizing greedily a modularity score after trying various grouping operations on the network. By using this simple greedy approach the algorithm is computationally very efficient.

[1] Fortunato, Santo. "Community detection in graphs." Physics Reports 486, no. 3-5 (2010).

[2] V.D. Blondel, J.-L. Guillaume, R. Lambiotte, E. Lefebvre. "Fast unfolding of communities in large networks." J. Stat. Mech., 2008: 1008.

<img src="https://github.com/Linkurious/linkurious.js/wiki/media/louvain-before-400.png" alt="Before" width="300">
<img src="https://github.com/Linkurious/linkurious.js/wiki/media/louvain-after-400.png" alt="After" width="300">