# InteractME — Master specification

Status: pre-production. This document is the authoritative scope; implementation details are in architecture.md.

## Objectives
A standalone native-inspired radial interaction menu for GTA VI, targeting VISE / Luau. Combine verified native interactions and optional third-party mod actions. Hold to open, directional selection, configurable confirm/release, cancellation, nested menus eventually, contextual availability, keyboard/mouse/controller support, and minimal overhead. Do not modify the native weapon wheel without explicit technical justification.

## MVP
Six slots (proposed), configurable activation key, hold/open/close lifecycle, directional selection and highlighting, harmless actions, single execution, safe cancellation, focus cleanup, configuration and diagnostics. Mouse selection and controller behavior must be verified live. No production gameplay actions, nested wheels, slowdown or RydeME changes in initial prototype.

## Integration
RydeME Partner is the first intended integration: online/offline and current availability, later booking acceptance/decline, ride-type toggles, shorter-trip preference, phone app, passenger contact and cancellation subject to existing rules. RydeME owns dispatch, eligibility, memberships and state; phone/HUD/wheel must agree. Both mods must run independently. No RydeME changes without owner approval.

## Future scope
Individually verify vehicle controls (engine, doors, windows, lights, boot/bonnet, seats, inspection), player emotes/activities/clothing, NPC interactions, and context-sensitive on-foot/driving/passenger/nearby entity actions. Pet, delivery, fuel, police, recovery and survival integrations are possibilities, not commitments.

## Quality gates
No stuck controls, unintended native input, duplicate execution, persistent UI or registration leaks. Cache assets; avoid continuous entity scans and blocking calls. Measure idle/active script costs and frame times against baseline. Offline tests do not establish native runtime correctness.

## Governance
Research first; no production implementation before review. Maintain documentation centrally, isolate changes, test offline then locally where safe, commit verified checkpoints. Release packaging and publication require approval. Manual drag-and-drop package is the release target.
