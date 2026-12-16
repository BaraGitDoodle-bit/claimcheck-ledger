# ClaimCheck ledger v0

A public, pattern-level ledger of AI code-review claims and what happened when
each claim was checked by someone (or something) other than its author.

Each record in `records.json` follows `schema.json`: claim type, the three
gates (source re-read, independent second opinion, lab reproduction), the
final verdict (confirmed / refuted / unresolved), the decisive gate, and the
failure mode in plain language.

Records are abstracted to pattern level: no product names, no unpatched
vulnerability details, no exploit steps. The point is base rates — how often
a confident AI finding survives independent checking, and which gate catches
the false ones cheapest.

v0 contains 26 records distilled from a real audit programme (882 codebases,
December 2026). It is a seed, not a statistic: the full dataset target is
>=400 records.
