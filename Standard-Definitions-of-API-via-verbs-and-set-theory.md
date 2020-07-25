Copyright NavAbility (2020) - All rights reserved.

# Establishing The verbNoun Matrix

The DFG/Caesar SLAM API is devised from the Apollo Draper guidance computer interface method where functions follow a standardized structure:
```julia
verbNoun[Noun|Adjective][!](::NounType[,..., defaults=defaults; kwargs=defaults])
```
which will allow us to easily write far reaching documentation by separately defining what each of the `verb`s and `Noun`s mean, so the user can interpolate function meanings.  `Adjective`s are optional, and API is `camelCase`.  In fact, a shorthand is used via Julian multiple-dispatch, see below.

Exclamation [`!`] is optional at end of function to indicate---as is convention in Julia---that arguments might be updated by/during the function call (since pass by reference is standard in Julia).

## Shorthand Naming via Multiple Dispatch

Whenever it is sensible to do so, one can use the type information of the argument to act as a Noun in the `verbNoun` definition, for example:
```julia
verb(::NounType, ...)
```
This could result in calls such as: 
```julia
getBelief(::DFGVariable) # as a shorthand version of getVariableBelief
```

Sometimes (but not always) we can simplify to high levels of abstraction, e.g.:
```julia
list(::AbstractDFG) # or even in this particular case, akin to bash
ls(::AbstractDFG)
```

Since Julia is a statically typed language, it is safe to use the shortcuts of `verb[Noun|Adjective*][!](::NounType...)`.  As a general policy, the decision was made to implement the logic inside the shorthand method definition; and then also include a `const` alias wrapper to the more verbose full `verbNoun[Noun|Adjective*][!]([::NounType|*]...)` definition for when a user tries to guess the full `verbNoun` interface.

A few examples for graph operations is pictorially shown [here in the docs](https://juliarobotics.org/DistributedFactorGraphs.jl/latest/ref_api/).

### Special Case (Internal Variables/Functions)
Underscore `_verb*` is a reserved convention for internal functions and variables 
that may not necessarily be useful to a user who is not interested in the internal 
developer aspects of the source code.  These functions, however, still follow
the general *verbNoun* convention as far possible.

### Function argument ordering proposal
See Julia documentation on [function argument ordering](https://docs.julialang.org/en/v1/manual/style-guide/index.html#Write-functions-with-argument-ordering-similar-to-Julia-Base-1)

Open issues at Caesar or DFG regarding the definitions here -- guidelines are that the definitions should be short, exact, and orthogonal to other verbs and Nouns as far possible.  API design follows from these definitions, so they need to be accurate.  Any mistakes or difficulties move to API v1.1 or even v2.0 if required.  Once ratified, API v1.0 is intended to be an LTS specification.

# **verb** (Action)

`verb` | Definition
-------|---------------------------------------------
`add*[!]`  | Add new data to an existing data structure, similar to `push`. <br> add the value at a given key if it doesn't exist (strict add)
`append*[!]` |  Add to the end of collection `A` the elements of collection `B`.
`push*[!]` | Reserved. (Similar to `add`, but other distributed cases likely)
`set*!`  | set new memory location for field of struct (mutables).
`update*!` | Update data at a given key if it exists, else `add`
`merge*[!]`  | Construct a merged collection from the given collections. If the same key is present in another collection, the value for that key will be the value it has in the last collection listed (updated). &#x1F534; Does this create a third collection?  DF, think it depends on use of [!]. Yes, [!] follows the standard julia style guide to overwrite the first collection.
`union*[!]`  | Combine distinct data from two or more collections/containers/graph of the same (or similar) types into one collection/container/graph of the particular but most similar type.
`join*[!]`   | Join two or more of the same type T objects (regardless of value) together and return new memory result of the same type T.
`clone`  | Reserved, no immediate use defined.
`duplicate` | Reserved, like to be used for shorttape, longtape duplication roles.
`copy`   | Create a shallow copy of an object: the outer structure is copied, but not all internal values.
`deepcopy` | Create a deep copy of an object: everything is copied recursively, resulting in a fully independent object.
`view` | Reserved. e.g. viewSubgraph. Like getindex, but returns a view into the parent instead of making a copy. <br> &#x1F534; DF, this is similar to a shallow copy, but maybe the verb can be used to emulate a shallow copy for DB cases that can only do deepcopy.  Also, CloudDFG object is already a view? Or, getSubgraphSummary (i.e. DataLevel0) is needed by the caller rather than a `view`. 
&#x1F534; | Functions such as `getSummary`, `getDuplicatedEmptyDFG`, `getAdjacencyMatrix` does not fit in 100% with existing definition of `get` as it does not access, but rather create/build. Do we maybe just use it as `summaryDFG`, `adjacencyMatrix` and `duplicateEmptyDFG`/`copyEmptyDFG`/`emptyDFG`, update `get` definition, use `build` from above, or a new verb such as `construct`/`make`/`create`. <br> JT-I like the constructor like approach of `summaryDFG`. <br> DF - I'd still push for using the correct (possibly new) verb.  Do `build` / `calc` / `generate` / `empty` and `copy` verbs not already partially fit some of these cases?  <br> Missing `Noun`s such as `Summary`.
`build` | Build a structure from readily available data, likely involving symbolic operations and little numerical calculations.
`generate` | Generate a structure, likely not using (or requiring) too much other data; and likely does not require any persisted state beyond the generation logic itself.
`similar` | Duplicate or similar object (likely Adjective `Empty`), to be used in the same was as Julia base `similar`.
`load`   | Load data from persistent storage, likely into some specialized data format.
`get`   | accessor to get memory for field of struct. <br> Return the value stored for the given key (by reference if possible)
`find` | perform calculations to find something.
`has`  | similar to exist.
`exist` | return `::Bool` on whether an individual element exists inside the given collection object.
`list` / `ls` / `lsf` | List the contents of an existing (composite) data container/object in an intelligent way.
`is`   | Open ended logic test returning `::Bool` based on the Noun and arguments.
`show`   | Abstract show interface if no better description of visualization is available.<br>&#x1F534; I would suggest: https://docs.julialang.org/en/v1/manual/types/#man-custom-pretty-printing-1
`print`  | print to console.
`describe` | more verbose description of a Noun or object, likely associated with output stream, default console.
`length` | Return the number of elements in the collection
`empty*!` | Remove all elements from a collection
`delete*!`  | remove key [and data] at a given key if it exist, return data
`accumulate*[!]` | Perform numerical computations from available data which tend to accumulate values a chain of some kind, likely used in helper functions to simplify or improve user experience with PPE results.
`calc`   | Perform calculations from readily available information, and usually smaller lighter numerical computations.
`solve*!`  | Perform inference operations, either through stochastic or parametric means.
`execute*!` | Perform specified task, likely a point of no return.
`plot`   | 2D plots stacked together, such as top down XY, etc.
`draw`   | 3D drawing / visualization, may include abstract visualization of graph topology.
`unconditional` | Not subject to any conditions. 

### Also possible (Using Base/Core Convention)

Proposal   | getindex/setindex! and iterators, I like the syntax
-----------|-------------------------------------------------------
`getindex` | Retrieve the value(s) stored at the given key or index within a collection. The syntax a[i,j,...] is converted by the compiler to getindex(a, i, j, ...).
`setindex!` | Store the given value at the given key or index within a collection. The syntax a[i,j,...] = x is converted by the compiler to (setindex!(a, x, i, j, ...); x).
iterators | The use of iterators and broadcasting

# **Noun** (Object)

`Noun`      | Definition
------------|---------------------------------------------
`Label`     | A single identifier that is unique within each user, robot, and session combination -- but not necessarily unique across session, robots, or users.
`Variable`  | A group of free dimensions representing the parameters or decision values that must be assigned during inference, and are only defined by their connected factors (dependence) and the mixed-manifold domain over which the values can exist; the values should be assumed as parameters that are used to produce an approximate function which represents the estimated belief (probability density/distribution).
`Factor`    | Algebraic structure (i.e. functions) that models how different variables are related to each other, along with a stochastic uncertainty model, through connectedness in the factor graph.  Factors can also depend on internal parameters which can be solved iteratively through a separate “inverse” inference process.  Factors can be n-ary (implying only relative data) or a prior (see Prior).
`Node`      | More abstract definition to represent either `DFG.Factor` or `DFG.Variable`.
`Timestamp` | The best estimate of when an event occurred in real time.
`Tags`      | Additional “meta-labels” helping to describe, index, group, or organize information, for example LANDMARK, or POSE.
`Initialized` | Whether a data element has numerical values which are ready to be used by either calc or solve actions.
`Marginalized` | Whether a component should be used or treated as marginalized (i.e. frozen) for solve actions.
`Marginal`  | The belief over specific dimensions only.
`Belief`    | The probabilistic belief estimate (i.e. and approximate function) of a variable; might also imply measurement process belief is certain situations.
`Estimate`  | DO NOT USE.  See `Belief`; note that `Estimate` does in no way refer to `PPE`.  For parametric estimates see `PPE` exclusively.
`Points`    | Nonparametric points used to construct a `Belief`.
`Solved`    | Whether a component contains numerical values following a successful solve action.
`Solvable`  | Integer value used to mark whether certain computations (verb actions) such as `solve` can be performed; also note this is used as inequality test for all values larger than 0, or 1, etc.
`SolveCount`  | Integer value indicating the number of solves that have been done on a specific solve key
`Tree`      | A symbolic refactoring of a factor graph object as cliques in an a cyclic graphical structure (also stored as nodes and edges).
`Clique` | A node in the tree representing a subset of variables and factors from the factor graph, adhering to the chordal Bayes net property. <br> &#x1F534; `Cliq` will be deprecated in favor of `Clique`.
`Graph`     | Generally referring to a factor graph object, likely a DistributedFactorGraph.jl container type.
`PPE`       | Parametric Point Estimates, a product derived from the full marginal estimate of some variable. 
`Statistics`/`Stats` | Higher level abstraction of stochastic values, including variables or factors, likely used for analysis or verification purposes.
`Neighbors` | Variables have factor neighbors andnvisa versa; while 2nd tier neighbors are of the same type, etc.
`Prior`/`Priors` | Unary factors, that is with only a single variable edge — Algebraic significance is these factors are the only allowable way to introduce so called absolute data about a variable.  
`Softtype` <: InferenceVariable | Variables also have type information which helps describe the manifolds and domains on which the variable exist.  Softtypes are not always stringently enforced.
`Session` | A unique name for each sequence of variables and factors (along with metadata) that constitute one session/run of a robot or device.
`Robot` | The unique identifier for each robot or device used.
`User`  | A unique identifier for each user.
`Data`  | Concept for a `Entry=>Blob` pair data store that is weakly connected to the actual factor graph object -- i.e. separate store that can be synchronized at user convenience.
`Entry` | Part of an `Entry => Blob` data pair.  Multiple `Entry`s can be maintained for each `Node` in the graph as a unique key + meta info such as `MIME`, `description`, etc.
`Blob` | Part of an `Entry => Blob` data pair, where `Blob` representes an immutable piece of data described by and retrieved from any store by whomever/whatever has the `Entry` record and authorized + bandwidth access.
`Smalldata` | &#x1F534; Pollutes the graph, but a convenient way to store a couple of bytes directly in the graph.  Use this with caution and keep it small and simple.  See [JuliaRobotics/DistributedFactorGraphs.jl#509](http://github.com/JuliaRobotics/DistributedFactorGraphs.jl/issues/509)
`BigData`  | &#x1F534; Discontinued, use `Data` Noun instead.
`Summary` | &#x1F534; ?

# **Adjective** (Special)

`Adjective` | Definition
------------|---------------------------------------------
`Type`      |
`Atomic`    | Various multithreaded operations require atomic operations.
`Parametric` |
`Mean`      |
`Max`       | 
`Suggested` | 
`Modes`     | 

# Common Keyword-arguments

`keyword`   | Definition
------------|---------------------------------------------
`tags`      | Metadata representing tags that help annotate a Noun object.
`graphinit` | Initialize variables (maybe factors too) using distributed factor graph object.
`treeinit`  | Initialize variables using Bayes/junction tree derived from distributed factor graph.
`solvable`  | &#x1F534; Integer value used to mark whether certain computations (verb actions) such as `solve` can be performed; also note this is used as inequality test for all values larger than 0, or 1, etc.
`solveKey`  | &#x1F534; Super-solves key, defaults to mmISAM `:default`, WIP :parametric
`mimeType`  | Format in which data is stored similar to Internet use of mime definitions, most likely relates to `Data` (aka `BigData` blobs) -- e.g. `image/raw/rgb/672x376`.

#### Deprecation of Struct Fields

Has moved here: http://github.com/JuliaRobotics/IncrementalInference.jl/wiki/Coding-Templates#deprecate-struct-field


Notes:
- getSofttype returns Symbol, other drivers return full type -- &#x1F534; DF, this is obsolete and should be dropped in favor of just the `getSofttype<:InferenceVariable` as hydrated object -- see [DFG#237](https://github.com/JuliaRobotics/DistributedFactorGraphs.jl/issues/237).

# Usage Example

Guess we should compile a more standard language here -- something that is consistent and user guesses should be right as frequently as possible.  Perhaps functions are aways  `verbNoun[Special]`:
-  `getVariable`, `getVariableIds`, `getLabel(<:AbstractVariable)`
- `getMarginalBelief(<:AbstractDFG, ::Symbol)`
  - RESOLVE `getMarginalPPE(...)` vs `getVariablePPE`, but both probably fine too.
- `isInitialized!`, `findVariableNearTimestamp`, `findFactorNearTimestamp`
  - RESOLVE `isVariableSolving(..)` vs `isSolveInProgress(..)`
  - I think that's my fault - generally we have used `is` prefix for boolean operators in Java. That is leading to confusion, it's just best to switch to `getVariableSolving`.

Can define standard verbs and nouns and populate the matrix between them as where sensible.

## Additional Requirements

- Suggested that for accessors, Nouns follow the same fieldnames as in structs as much as possible https://github.com/JuliaRobotics/DistributedFactorGraphs.jl/pull/230#discussion_r356135087.
- **Remember** normal Julia convention of any function that will update values in the argument references have suffix `!` -- e.g. `setTimestamp!`.

# References

- [DFG #232: [API] request name changes timestamp / tags -> getTimestamp/getTags](http://github.com/JuliaRobotics/DistributedFactorGraphs.jl/issues/232)
- [DFG #182: Standardize graph CRUD API for update/merge/union](http://github.com/JuliaRobotics/DistributedFactorGraphs.jl/issues/182)
- [DFG #315: setTimestamp](http://github.com/JuliaRobotics/DistributedFactorGraphs.jl/issues/315)
- [DFG #391: addDataEntry!](http://github.com/JuliaRobotics/DistributedFactorGraphs.jl/issues/391)
- [DFG #403: Entry or Element](http://github.com/JuliaRobotics/DistributedFactorGraphs.jl/issues/403)
- [DFG: #509: Smalldata as Blob-less](http://github.com/JuliaRobotics/DistributedFactorGraphs.jl/issues/509)

-------------------

[WIP]

- SC - I'm going to move this to docs, using this as a place to formulate thoughts.
  - &#x1F534; DF, how about keeping this in a Tech Dev Wiki alongside API Spec Wiki?

# DFG Design

Couple notes:
- Things that are dictionaries (e.g. variables/factors, estimates) I'm just assuming we're using add/update/delete/list. Similar to LightGraphs API. 
  - &#x1F534; DF, i suggest we follow `verbNoun[Special]` for all functions.
  - Yes, it would just be 4 verbs - add/update/delete/get.
- For lists (e.g. tags) we just use the same, except there is no update method. You can add and delete from the list. An optional extra is to include an update that actually sets the list with the given items.
  - &#x1F534; DF,  suggest we follow `verbNoun[Special]` for all functions.
  - SC, Yes, it would just be 4 verbs - add/delete/get.
- &#x1F534; DF, while the design and API language are related, the API is a human consideration while the data design etc is a technology consideration.  
  - SC, not sure what you mean by this, could you clarify?

## Terminology

- Primary structures - these are the root structures in the factor graph:
  - Variables: SkeletonDFGVariable, DFGVariableSummary, DFGVariable
  - Factors: SkeletonDFGFactor, DFGFactorSummary, DFGFactor
  - &#x1F534; DF, i see `Variable` and `Factors` as `Noun`s from an API language perspective.

## General API Philosophy

- Everything is passed by reference, unless it cannot be (e.g a DFGVariable from CloudDFG)
  - The effect of this is if I update solver data, or a property on a returned DFGVariable, it will update directly in the graph. The CloudGraphs driver is exception.
  - Another effect of this is that as a user I don't need set operators. E.g. I can work with DFGVariable.tags as I like, and the set operators are just for convenience (the graph is updated in place and I don't need to explicitly set the variable back into the graph for the tag update to be applied). An exception to this is label and timestamp as they are first-class citizens of the variable - they require that a new variable or factor is created to perform the update.
- Increasing levels provide increasing levels of detail (e.g. for a variable - level 0 = DFGSkeleton = label+tag. Level 4 = everything and big data).
  - &#x1F534; DF, `DataLevel1` is not a replacement for `DataLevel2`.  `DataLevel1` exists as a convenience for users that do not want to engage with solver details, but it is not a replacement to hide the full marginal belief estimate at the heart of the entire Caesar.jl ecosystem.
- Primary structures (i.e. DFGVariable/DFGFactor) are immutable (I'm still not convinced this is necessary for performance, but going with it for now [would like to see a performance test]. It does help with good practices though)
  - The effect of this is properties on first-class structure (label, timestamp) cannot be updated in place and require the variable is removed/re-added for the update to work
    - &#x1F534; DF, adjacent to this discussion of how to use these fields is the design which are either `mutable` or `immutable`.  There are [strong reasons for working with `immutable` structures](https://docs.julialang.org/en/v1/manual/types/#Composite-Types-1), but part of the long term strategy not immediately required. 
    - SC - Sure, I trust that you have read more on it and I see other benefits, but discussions about performance are very general, e.g. above article says "It can be more efficient."
- Get operators (getters) generally exist for two reasons - either the property does not exist in the inner structure (e.g. getEstimateDict) or we are concerned the property name may change.  
- Set operators (setters) generally exist for three reasons - either the structure is immutable (e.g. timestamp and label), there is logic underneath the set, or you have a copy of the datastructure and want to set it back in the graph.
  - &#x1F534; DF, as above, setters are a clear example of tension between Design and User API -- suggestion is to **FIRST** ratify the `verbNoun` definitions **BEFORE** trying to resolve both design and API challenges in a single discussion -- I strongly feel that the entire API should not follow from a design issue on setters.  In other words, we need to be precise about what `add/append/set/merge/union/push/put` means as a `verb`, which (i hope) will then result in us writing more than one function as a "setter".  I feel the word "setter" might over-simplify all issues relating to Design and API.  Julia itself is also finding it's way through this API business -- eg. `push[!]` on data containers like `Array/CircularBuffer`, but `put!` on others like `IOBuffer/Channel`.
- We generally recommend using the getters and setters if they exist.
  - &#x1F534; DF, i recommend users refer to the API definitions to find the right* setter and see which options exist in different situations: `add/add!/push/push!/union/merge/set/put`.
  - SC - Sure, so to address that here: I'm suggesting that we have 4 CRUD verbs (add, get (or list), update, delete) and a few periphery ones (draw, etc.). I don't see a need for more, honestly, at least for general graph operations (adding estimates, solves, etc.). We may need set operators (union, intersect, etc.) if we are combining graphs. 

## Operations on the Graph

The graph currently works on a CRUD model - addVariable!, getVariable, updateVariable!, deleteVariable!, ls.
- They return either the updated/retrieve structure, nothing if it cannot be found, or an exception if there was an underlying error (e.g. communication failure).
- add* will add it if it doesn't exist and return nothing if it already exists (strict add)
- update* will update an existing entry, and add if it doesn't exist (permissive update)
  - As far as I can tell this would be best to do a merge update for all fields in the object (e.g. tags, solverDataDict, etc.) so that you can use it in conjunction with `getVariable(dfg, :a, :parametric)` to work only against the parametric solver dictionary. I know we called this mergeUpdate, but it's overly wordy so as long as the functionality is understood, we can just say update is a merge update. 
  - To separate the functionality, I suggest a `setVariable()` that does a complete overwrite. 
- `getVariable` or `getFactor` have the option to get a specific solver key, which will return only that subset of solver data and estimates. 

## Operations on the Graph Elements

Primary structure for all nodes:
- label and timestamp (immutable properties)
  - `getLabel(variable/factor) and getTimestamp(variable/factor)` both just return x.label and x.timestamp respectively
  - `setLabel(dfg, variable/factor, newlabel)` and `setTimestamp(dfg, variable/factor, newtimestamp)` both replace the complete variable or factor in the graph and return the new element.
- solvable
  - `getSolvable(variable/factor)` and `setSolvable(variable/factor)` get/update a mutable dictionary of node properties.
- tags (mutable list property for Summary and Variable types, not skeleton) [TBD - this is technically a list, so little strange] 
  - `getTags(variable/factor)` returns element.tags.
  - `addTags(variable/factor, tags)` adds the tags if they don't exist (permissive add)
  - `deleteTags(variable/factor, tags` removes the tags if they exist (permissive delete)
  - `setTags(variable/factor, tags)` sets the tags to the provided list [optional method, maybe for backward compatibility]

Primary structure for variables:
- [TBD] `getSofttype(dfg, variable)` returns the softtype (<: InferenceVariable) for the variable

Primary structure for factors:
- None

This is all the primary elements of all nodes. Beyond this are properties of each variable or factor:

### Estimate Data

Dictionary with operators. Update is permissive (updates what it has, i.e. merge).

### Solver Data

Dictionary with operators. Update is permissive (updates what it has, i.e. merge).

### Big Data

Dictionary with operators. Update is permissive (updates what it has, i.e. merge).

### Small Data

Dictionary with operators. Update is permissive (updates what it has, i.e. merge).

## Functions 

Functions Common to all Graph Types:
- Existence: `exists(dfg, Union{Symbol, DFGNode})::Bool`
- Connectivity checks: `isFullyConnected(dfg)::Bool` and `hasOrphans(dfg)::Bool`
- 
### Find Functions
- `findClosestTimestamp`
  - &#x1F534; DF, if we follow `verbNoun[Adjective]` closely this becomes `findTimestampClosest`, although its probably not serious to define both in particular cases like this?
- `findVariableNearTimestamp`
  - &#x1F534; DF, if we follow `verbNounNouNAdjective` closely this becomes `findVariableTimestampNear`
...