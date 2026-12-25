# Proposed integration contract

Design only; no actual VISE or RydeME signatures are asserted. Investigate VISE exports/events and their exact serialization, discovery, reload and error semantics. Do not share callbacks across isolated runtimes unless explicitly supported.

Provider metadata: stable provider ID, API version, action descriptors (namespaced ID, label, icon, category, priority, availability, enabled state, confirmation, optional nested menu). Consumer queries current state, requests action by ID with validated arguments, handles structured result and refreshes on provider state change. Provider owns validation and authoritative state.

Proposed logical operations: get_api_version, get_status, get_actions, execute_action. RydeME availability adapter may offer set_online. These are conceptual names only.

Handle absent providers, version mismatch, duplicate IDs, deregistration, hot reload, errors and stale state. Revalidate at dispatch. Test two dummy providers before RydeME changes. Publish SDK examples only after verification.
