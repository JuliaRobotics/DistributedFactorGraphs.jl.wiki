### Usage Example

Guess we should compile a more standard language here -- something that is consistent and user guesses should be right as frequently as possible.  Perhaps functions are aways  `verbNoun[Special]`:
-  `getVariable`, `getVariableIds`, `getLabel(<:AbstractVariable)`
- `getMarginalBelief(<:AbstractDFG, ::Symbol)`
  - RESOLVE `getMarginalPPE(...)` vs `getVariablePPE`, but both probably fine too.
- `isInitialized!`, `findVariableNearTimestamp`, `findFactorNearTimestamp`
  - RESOLVE `isVariableSolving(..)` vs `isSolveInProgress(..)`

Thinking out load, we can then define standard verbs and nouns (thats nothing new) but then populate the matrix between them as is sensible.

### Standard Definitions

**Please** edit and add definitions here -- guidelines are they should each be short and exact.  API design follows from these definitions, so they need to be accurate.

Functions are suggested as `verbNoun[Special]`, which will allow us to easily write far reaching documentation by separately defining what each of the `verb`s and `Noun`s mean, so the user can interpolate function meanings in case the rest of the docs are not up to scratch yet.

**verb**
- `get`: accessor to get memory for field of struct.
- `set`: set new memory location for field of struct (mutables).
- `find`: perform calculations to find something.
- `has`: similar to exist.
- `exist[s]`: return `::Bool` on whether an individual element exists inside the given collection object.
- `is`
- `list` / `ls` / `lsf`
- `build`
- `add`
- `append`
- `accumulate`
- `duplicate` / `clone`
- `merge`
- `update`
- `join`: Join two or more of the same type T objects (regardless of value) together and return new memory result of the same type T.
- `solve`
- `calc`
- `draw`
- `plot`
- `show`

**Noun**
- `Variable`
- `Factor`
- `Timestamp` / `Tags`
- `Initialized`
- `Marginalized`
- `Solved`
- `Solvable`
- `Tree`
- `Graph`
- `PPE`
- `Neighbors`
- `Prior`/`Priors`
- `Softtype` - <: InferenceVariable
  - getSofttype returns Symbol, other drivers return full type -- &#x1F534; DF, this is obsolete and should be dropped in favor of just the `softtype` as hydrated object -- see [DFG#237](https://github.com/JuliaRobotics/DistributedFactorGraphs.jl/issues/237).

**Special**
- `Parametric`
- `Mean` / `Max` / `Modes` / `Suggested`

## Additional Requirements

- Suggested that for accessors, Nouns follow the same fieldnames as in structs as much as possible https://github.com/JuliaRobotics/DistributedFactorGraphs.jl/pull/230#discussion_r356135087.
- **Remember** normal Julia convention of any function that will update values in the argument references have suffix `!` -- e.g. `setTimestamp!`.

# References

- [DFG #232: [API] request name changes timestamp / tags -> getTimestamp/getTags](https://github.com/JuliaRobotics/DistributedFactorGraphs.jl/issues/232)
- [DFG #182: Standardize graph CRUD API for update/merge/union](https://github.com/JuliaRobotics/DistributedFactorGraphs.jl/issues/182)