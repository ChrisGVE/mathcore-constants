# mathcore-constants

Physical, mathematical, and chemical constants with units, uncertainty, and
source citations for the mathcore/thales ecosystem.

Provides:

- A registry of named constants (speed of light, Planck's constant, Avogadro's
  number, π, e, γ, …) keyed by stable enum ids
- Each constant carries a value, its unit (as a `mathcore_units::UnitExpression`), an uncertainty
  (where applicable), a citation to the authoritative source (CODATA, IUPAC,
  IAU, mathematical definition), and a domain tag (physics, math, chemistry,
  astronomy, …)
- Serde-capable wire format (opt-in via `serde` feature)
- Category filters (`constants_by_domain(Domain::FundamentalPhysics)`, etc.)

## Status

**Pre-release.** The specification (MC-1…MC-N) is being drafted; API will
settle before the `0.1.0` release to crates.io. Its units follow the frozen
specification of mathcore-units; the type that holds a value is still open.

## Relationship to thales

This crate is an independent member of the thales family of libraries. It is
consumed by thales for symbolic-with-constants evaluation, by mathlex for
M-R3 annotation resolution, and by mathlex-eval for numeric substitution.
Once `0.1.0` ships, new constants are compatible 0.1.z releases and anything
breaking is a new 0.y release.

## Install

Not yet published to crates.io. Track this repository for release readiness.

## License

Apache License 2.0. See `LICENSE`.
