- When different stakeholders use the same term differently, call out the polysemy in the
  Glossary and note that this likely signals a bounded context boundary. Don't force a
  single definition — capture both and mark the boundary.
- State scale expectations numerically: concurrent users, events/second, data growth rate.
  "Scalable" is not a specification. Include the team size maintaining the system —
  this constrains architectural complexity (you can't operate more services than you have
  people to maintain them).
- When describing system interactions, prefer event/outcome language over
  request/response language unless the interaction is genuinely synchronous.
  But: if the system is small (single team, < 100 events/day), don't force distributed
  framing onto what might be a well-structured monolith.

Before writing, also:

- Assess the domain and scale characteristics:
   - What are the distinct "languages" in this problem? (e.g., do stakeholders use the
     same terms with different meanings?)
   - What are the natural model boundaries? (Where do stakeholders stop agreeing on
     definitions?)
   - What is the expected scale: events/day, users, concurrent operations?
   - What are the latency expectations at user-facing boundaries?
   - What failure modes must the system tolerate?
   - How many teams will maintain this? (Conway's Law: team boundaries constrain
     context boundaries.)
   If the system appears to have multiple domain models or multiple stakeholder languages,
   capture this in the Domain Model Sketch. Do not resolve it — surface it for requirements
   and design to address.

In the "Constraints & Invariants" section:

Domain and distribution constraints (include when applicable):
- Domain model: [single unified model | multiple models with boundaries at <X, Y> |
  unclear — needs design-phase resolution]
- Operational scope: [single-team research tool | multi-team platform | production service with SLAs]
- Communication default between boundaries: [async message-driven | sync RPC | TBD based on scale]
- Consistency model: [per-aggregate immediate, inter-aggregate eventual with <N>ms budget |
  TBD — design-phase decision]
- Scale reality: [<N> events/day current, <M> projected 12-month | actual measurements available: yes/no]
- Team capacity: [N people maintaining this system — constrains operational complexity]
