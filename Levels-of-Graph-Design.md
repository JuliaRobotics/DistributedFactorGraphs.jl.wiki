# Background

Also see the data design: https://github.com/JuliaRobotics/Caesar.jl/wiki/Data-Design-for-Caesar-RoME-IIF

# Suggested 4 Graphing levels:

- Skeleton{Variable/Factor} (read only) [design wiki](https://github.com/JuliaRobotics/DistributedFactorGraphs.jl/wiki/LightGraphs-Skeleton)
- Summary{Variable/Factor} GraphsDFG/LightGraphsDFG/CloudGraphsDFG / etc.
- DFG{Variable/Factor} (Legacy PackedVariable or PackedFactor)
- Full{Variable/Factor}

# Execption To Standardized Data Levels

Data level Skeleton, Summary, DFG are 99% consistent across all languages and serializations, but there are exceptions:

## Satellites

For performance per technology, GQL queries return vectors yet DFG internally use Dicts.  Special dispatches are needed to converge to dicts in the DFGs (aka SDKs)  to dicts keyed by label for:
- BlobEntries
- PPEs
- SolverData
