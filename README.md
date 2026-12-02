# akinGraph

Graph-based mapping of akin cell states across sites and patients.

`akinGraph` identifies transcriptional cell states in single-cell RNA-seq data,
connects them in a graph (pairwise modularity + minimum spanning tree), and
classifies each state by how it relates to a grouping variable such as the
anatomical site: shared across groups, carrying a group-specific signature, or
bridging states dominated by different groups. States from different patients
are then compared by their functional profiles and grouped into recurrent
communities.

**Status:** under development, not yet ready for use.
