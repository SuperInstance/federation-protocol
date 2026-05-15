# Federation Protocol — Multi-Fleet Coupling Exchange

## The Minimum Viable Federation

Two PLATO instances exchange ONE tile type: agent coupling summaries.

Fleet A publishes to Fleet B's coupling room:
{source_fleet, spectral_gap, agent_count, active_count, fleet_health}

That's it. No raw tiles. No agent-specific data. Just the coupling summary.

## Why This Is Enough

The coupling summary carries:
- Health signal (is the other fleet alive?)
- Load signal (how many agents?)
- Coherence signal (is the other fleet functioning?)

Three signals are enough to make federation decisions: route work to the healthy fleet, avoid the saturated one, trust the coherent one.

## The Falsifiation Test

Launch two dummy PLATO instances. Feed the same coupling data to both. If the spectral gaps differ by > 0.1 under equivalent conditions, the protocol is invalid.

## Related (May 2026)

The event bus pattern from PLATO-NG (6 event types, pub/sub) applies here.
Federated rooms communicate via the same tile protocol.
See plato-ng services/pubsub.py for the reference implementation.
