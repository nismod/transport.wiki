# Results from profiling the transport model - October 2018

Hashmap.get()


## Ideas

- Use EnumMaps where possible (shows a halving in calculation time)
- Edges could be an array which you can index into with edge id - more efficient than a map lookup
- This could be further extended by using pointers, but less clear how to build this memory structure (and what is the trade-off between development time and performance)
- One strong suggestion is to remove geography from the model. This should speed up route assignment and utility and consumption calculations and reduce memory use slightly.  The implications of this are:
  - pre-processing of assignment of nodes and edges to zones
  - pre-calculation of edge lengths
  - writing network structure (nodes and edges) in a different file format
  - enables a simpler, smaller, more customised graph structure and a new implementation of a pathfinding algorithm (removing dependency upon geotools within the model code and thus the use of hashmaps or SimpleFeature classes)
- Options for faster route finding
  - could an in-memory graph database enable very fast route finding over a network?
  - this requires some demonstration and proof of concept

## Qs

What is fast enough?