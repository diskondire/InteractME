# Proposed architecture

Decision: test the stock VISE quick-pick wheel first, then extend the UI Kit using a project-owned component if necessary. Do not modify framework libraries. Custom radial rendering is a fallback only if measured input/rendering constraints warrant it. This decision is provisional pending exact-version research.

Flow: input → wheel lifecycle → context snapshot → registry → action dispatcher → provider/native adapter → state refresh.

Modules: core (registry, dispatch, lifecycle), UI/input, context, integration adapter, configuration. Keep native and third-party actions separate. Context computed on opening and refreshed only as required; revalidate at execution. State machine: Closed → Opening → Active → Closing → Closed; cleanup on cancel, unload, context loss and errors. Action execution at most once per activation. Focus ownership must be explicitly acquired/released.

Proposed layout after research: src/{interactme,core,context,wheel,input,integration,config}.luau; assets/{icons,textures}; examples; tests/{offline,integration,live}; tools/diagnostics; packaging. No empty scaffolding or production code required yet. Investigate manifest-based packaging before choosing install layout.

Performance: proposed idle ≤0.05 ms and active ≤0.30 ms per script tick; targets not measured guarantees. Benchmark baseline and loaded runs; include tail frame times, allocation/registration counts, 1,000 open/close cycles and unload.
