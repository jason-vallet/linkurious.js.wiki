Use the [[Graph API]] to add nodes and edges to Sigma. 

You may load data from external sources using the [JSON parser](https://github.com/Linkurious/sigma.js/tree/develop/plugins/sigma.parsers.json) or [GEXF parser](https://github.com/Linkurious/sigma.js/tree/develop/plugins/sigma.parsers.gexf). 

Users of the [Neo4j](http://neo4j.com/) graph database can connect directly to Neo4j using the [Cypher parser](https://github.com/Linkurious/linkurious.js/tree/develop/plugins/sigma.parsers.cypher). :warning: Use it in development or for proof-of-concept only due to the security hole it involves.