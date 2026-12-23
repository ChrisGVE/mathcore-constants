# mathcore-constants — Specification

**Version:** draft-2 (2026-12-23)
**Status:** draft, pre-freeze
**Target release:** v0.1.0
**Crate kind:** data-only (types + catalog; no algebra, no computation)

This document specifies the authoritative contract for `mathcore-constants`.
It depends on, and must be read alongside, `mathcore-units/SPECIFICATION.md`,
version 1, frozen on 2026-12-22.
Every `ConstantId` variant defined in mathcore-units § 4 has exactly one
`ConstantSpec` entry here. Types, field names, and wire format described in
this document are frozen for the v0.x series once accepted, and change only
by the rules of § 13.

---

## 1. Scope and non-goals

### 1.1 In scope

- The `ConstantSpec` static catalog entry — per-constant value, unit,
  uncertainty, citation, domain, and display metadata.
- The `Citation` type and `CitationSource` enum — authoritative source
  attribution for every constant.
- The `Uncertainty` enum — exact, standard, or relative.
- The `Domain` enum — coarse categorization for filtering.
- The complete v0.1.0 catalog: one `ConstantSpec` per `ConstantId` variant.
- Public lookup API: by id, all, by domain.
- Serde wire format (opt-in).
- `no_std + alloc` support.

### 1.2 Out of scope

- Uncertainty propagation through arithmetic — deferred; no crate of the
  family does it when this one ships 0.1.0 (§ 8.4).
- Unit conversion or dimension checking — lives in unitalg.
- Arc<Expr> interop — mathcore-constants does not touch thales internals.
- The `ConstantId` enum definition itself — lives in mathcore-units § 4
  so that `Conversion::FromConstant` in mathcore-units can reference
  constants without holding values.
- Currency, empirical material properties, or time-varying quantities.
- A Swift interface. 0.1.0 has no `ffi` feature and no Swift package, like
  mathcore-units. Whether constants reach Swift, and in what form, is decided
  by the Swift design of thales, whose package would carry them.
- Planck units (Planck length, Planck time, Planck mass) — deferred to
  a future catalog addition, not v0.1.0 scope.

---

## 2. Types

### 2.1 `ConstantSpec` — catalog entry

```rust
#[derive(Debug, Clone)]
#[non_exhaustive]
pub struct ConstantSpec {
    /// Stable identifier, re-exported from mathcore-units.
    pub id: ConstantId,
    /// Numeric or symbolic value in canonical SI units.
    /// Uses mathlex::Expression to allow exact symbolic forms (π, ℏ = h/2π)
    /// and high-precision numeric literals side by side.
    pub value: Expression,
    /// Canonical SI unit of `value`, as a product of powers of named units:
    /// `&[(UnitId::Joule, 1), (UnitId::Kelvin, -1)]` for J·K⁻¹. Empty for a
    /// dimensionless constant. Read it with `unit_expression`. See § 2.1.1.
    pub unit: &'static [(UnitId, i32)],
    /// `Some(ExactByDefinition)` for exact constants (MC-8), the measured
    /// uncertainty otherwise. No catalog entry leaves it `None`.
    pub uncertainty: Option<Uncertainty>,
    /// Authoritative citation. Every entry must have one (MC-11).
    pub citation: Citation,
    /// Coarse domain for filtering via `constants_by_domain`.
    pub domain: Domain,
    /// Conventional symbol used in equations. e.g. "c", "ℏ", "N_A", "α".
    pub display_symbol: &'static str,
    /// Full conventional English name. e.g. "speed of light in vacuum".
    pub display_name: &'static str,
}

impl ConstantSpec {
    /// The unit as a mathcore-units expression, built by the rule of § 2.1.1.
    pub fn unit_expression(&self) -> UnitExpression;
}
```

`ConstantSpec` is not itself serde-capable as a static entry (like
`mathcore_units::UnitSpec`). Serde coverage is provided by `ConstantSpecWire`
for serialization contexts where data must cross a boundary (see § 10).

#### 2.1.1 The unit of a constant

A compound `UnitExpression` holds a `Box`, which cannot be created in a
`static`. The catalog therefore stores the unit as constant data, in the form
mathcore-units uses for the composition of a unit (its § 2.5.1), and
`unit_expression` builds the expression that mathcore-units § 4 asks this
crate to expose.

Rules for the stored slice, tested in CI:

1. Each `UnitId` appears at most once, with a non-zero exponent.
2. Positive exponents come before negative ones.
3. Every unit is the canonical SI unit of its quantity, that is, its
   conversion is `Linear` with scale 1. No prefix can be stored.

`unit_expression` builds the expression as follows. Factors keep the order of
the slice, and a product of more than two is nested to the left.

- A factor with exponent ±1 is an `Atom` without prefix. Any other factor is
  `Binary(Pow, Atom, Literal(n))`, where n is the exponent without its sign.
- Positive and negative factors: `Binary(Div, positive product, negative
  product)`. J·mol⁻¹·K⁻¹ is J / (mol · K).
- Positive factors only: their product.
- Negative factors only: `Unary(Inv, negative product)`. mol⁻¹ is Inv(mol).
- An empty slice: `Atom(Count)`, the dimensionless unit.

### 2.2 `Citation`

```rust
#[derive(Debug, Clone)]
pub struct Citation {
    /// Which authoritative body issued the value.
    pub source: CitationSource,
    /// Specific citation detail: DOI, URL, section reference, or textbook.
    pub reference: &'static str,
    /// Year the value was retrieved or confirmed against the source.
    pub retrieval_year: u16,
}
```

`Citation` borrows its text from the catalog, so it cannot be deserialized.
Its serialized form is `CitationWire` (§ 10.2).

### 2.3 `CitationSource`

```rust
#[derive(Debug, Clone, Copy, PartialEq, Eq, Hash)]
#[cfg_attr(feature = "serde", derive(serde::Serialize, serde::Deserialize))]
#[non_exhaustive]
pub enum CitationSource {
    /// CODATA 2022 recommended values of the fundamental physical constants.
    /// Primary source for physics constants.
    Codata2022,
    /// IAU 2015 nominal solar and planetary values (Resolution B3).
    Iau2015,
    /// IAU 2009 system of astronomical constants.
    Iau2009,
    /// IUPAC 2021 atomic weights (for atomic masses where relevant).
    Iupac2021,
    /// Fixed by SI 2019 redefinition or equivalent formal definition with
    /// zero uncertainty by construction (exact integer or exact rational).
    DefinedExact,
    /// Exact mathematical constant (π, e, γ, φ) whose value is established
    /// by mathematical proof, not physical measurement.
    Mathematical,
    /// Derived from other defined-exact or CODATA constants by an exact
    /// algebraic relation (e.g. R = N_A · k_B).
    DerivedExact,
    /// Placeholder for future extensibility (user-supplied constants).
    UserProvided,
}
```

### 2.4 `Uncertainty`

```rust
#[derive(Debug, Clone)]
#[cfg_attr(feature = "serde", derive(serde::Serialize, serde::Deserialize))]
#[cfg_attr(feature = "serde", serde(tag = "kind", content = "value", deny_unknown_fields))]
pub enum Uncertainty {
    /// Value is exact by definition — no measurement uncertainty.
    /// Used for SI-2019 defined-exact constants, derived-exact constants,
    /// and mathematical constants.
    ExactByDefinition,
    /// Standard uncertainty (1-sigma), expressed in the same units as
    /// `ConstantSpec::value`. Consumer chooses confidence interval.
    Standard(Expression),
    /// Relative standard uncertainty as a dimensionless fraction.
    /// For constants where relative precision is more natural to cite
    /// (fine-structure constant, gravitational constant).
    Relative(Expression),
}
```

Uncertainty is metadata only. This crate never propagates uncertainty
through arithmetic. Who will, and when, is in § 8.4.

### 2.5 `Domain`

```rust
#[derive(Debug, Clone, Copy, PartialEq, Eq, Hash)]
#[cfg_attr(feature = "serde", derive(serde::Serialize, serde::Deserialize))]
#[non_exhaustive]
pub enum Domain {
    /// Fundamental physics: c, h, ℏ, e, k_B, N_A, G, α, ε₀, μ₀.
    FundamentalPhysics,
    /// Particle and atomic-scale: electron, proton and neutron mass, Bohr radius, etc.
    Atomic,
    /// Nuclear: atomic mass unit, Compton wavelength, nuclear magneton.
    Nuclear,
    /// Astronomy: solar/earth/planetary masses, radii, luminosities, AU, ly, parsec.
    Astronomy,
    /// Chemistry: molar gas constant, Faraday, Rydberg, Stefan-Boltzmann.
    Chemistry,
    /// Pure mathematics: π, e (Euler's number), Euler–Mascheroni γ, golden ratio φ.
    Mathematics,
}
```

Domain is a coarse filter only, not a formal classification. A constant
like `StefanBoltzmannConstant` sits in `Chemistry` (it bridges
thermodynamics and radiation physics) while `ElectronMass` sits in
`Atomic` even though it is a fundamental particle. Placement decisions are
documented per constant in § 6.

---

## 3. Value representation

### 3.1 Why `mathlex::Expression`

Every `ConstantSpec::value` is a `mathlex::Expression`. This choice serves
three distinct cases:

1. **Defined-exact integers and rationals.** `SpeedOfLight` is exactly
   299 792 458 m/s; `ElementaryCharge` is exactly 1.602176634 × 10⁻¹⁹ C.
   These store as `Expression::Integer` or `Expression::Float` without
   rounding error concerns (the SI definition fixes the digits).

2. **Symbolic derivations.** `ReducedPlanckConstant` is h/(2π). Storing
   `Expression::BinaryOp(Div, PlanckConstant, BinaryOp(Mul, 2, Pi))` (or
   equivalent mathlex form) lets thales evaluate it symbolically and lets
   the value remain exact without numeric truncation of π.

3. **Mathematical constants with irrational values.** `Pi` and
   `EulerMascheroni` cannot be fully represented as floating-point
   without rounding. Storing them as `Expression::Constant(MathConst::Pi)`
   (or equivalent mathlex symbolic atom) lets symbolic CAS passes through
   thales propagate them exactly.

A plain `f64` field would lose exactness for defined-exact constants and
lose symbolic form for derived or irrational ones. `Expression` covers all
three cases in a single type that both mathlex and thales already understand.

### 3.2 Value/unit contract

`ConstantSpec::value` is always expressed in the canonical SI unit
identified by `ConstantSpec::unit`. The conversion path is:

```
user quantity (arbitrary unit)
  → unitalg converts to canonical SI
  → numerical comparison with ConstantSpec::value is valid
```

No "convenience values in non-SI units" are stored. If a consumer wants
the gravitational constant in CGS, it converts via unitalg.

### 3.3 Numeric precision for measured constants

Measured constants store as many digits as the authoritative source
provides. For CODATA 2022 values this is typically 8–12 significant
digits. Values are written as `Expression::Float` with the source's
stated digits; the trailing digits beyond `f64` precision are noted in
a comment in the catalog source but the stored `Expression` carries the
full stated precision using mathlex's arbitrary-precision float
representation where available, falling back to the source's given
significant figures.

---

## 4. Exact vs. measured constants

### 4.1 SI-2019 defined-exact constants

The 2019 SI redefinition fixed seven constants to exact values by
definition. These carry `Uncertainty::ExactByDefinition` and
`CitationSource::DefinedExact`:

| Constant | Exact value |
|---|---|
| SpeedOfLight | 299 792 458 m/s |
| PlanckConstant | 6.626 070 15 × 10⁻³⁴ J·s |
| ElementaryCharge | 1.602 176 634 × 10⁻¹⁹ C |
| BoltzmannConstant | 1.380 649 × 10⁻²³ J/K |
| AvogadroNumber | 6.022 140 76 × 10²³ mol⁻¹ |

(`ReducedPlanckConstant`, `MolarGasConstant`, `FaradayConstant`, and
`StefanBoltzmannConstant` are derived-exact from these five.)

### 4.2 CODATA-exact vs. CODATA measured

"CODATA-exact" in this spec means a constant whose uncertainty is zero
because SI 2019 fixed it. "CODATA measured" means CODATA 2022 provides
a best-fit value with a stated uncertainty, and that uncertainty is
non-zero. The distinction is encoded in `CitationSource` and
`Uncertainty` together:

- `DefinedExact` + `ExactByDefinition` → fixed by the SI, or by another formal definition (au, ly)
- `DerivedExact` + `ExactByDefinition` → exact algebraic combination of fixed values
- `Codata2022` + `Relative(x)` → measured with stated uncertainty
- `Iau2015` + `ExactByDefinition` → nominal value fixed by IAU resolution (§ 4.3)
- `Iau2015` or `Iau2009` + `Relative(x)` → mass derived from an IAU value and the measured G (§ 4.3)

### 4.3 Astronomical nominal values

IAU 2015 Resolution B3 adopts nominal values: fixed reference values, chosen for
consistency across models and exact by resolution. The solar radius, the solar
luminosity and the equatorial radius of the Earth are of this kind. They carry
`CitationSource::Iau2015` and `Uncertainty::ExactByDefinition`.

The resolution gives no masses. It fixes the mass parameters GM of the Sun, the
Earth and Jupiter, and asks that a mass in kilograms be expressed as GM / G with
the value of G stated. The masses here follow it, with G of CODATA 2022. The
Moon is not in the resolution; its mass is that of the Earth times the ratio of
the two in the IAU 2009 system of astronomical constants.

A mass therefore carries the relative uncertainty of G, 2.2 × 10⁻⁵. The nominal
GM is exact, and that of the Moon ratio, 3.3 × 10⁻⁸, is negligible beside it.
The four masses and G are fully correlated: in a product G · M the uncertainty
cancels, which a consumer that treats them as independent does not see.

### 4.4 Mathematical constants

`Pi`, `E`, `EulerMascheroni`, and `GoldenRatio` are stored symbolically
(as mathlex symbolic atoms, not truncated floats). They carry
`CitationSource::Mathematical` and `Uncertainty::ExactByDefinition`.
A consumer requesting a numeric approximation calls mathlex-eval's
numeric evaluator, which provides IEEE 754 double precision or
arbitrary precision depending on the caller's context.

### 4.5 VacuumPermeability: the post-2019 shift

Before 2019, μ₀ = 4π × 10⁻⁷ H/m exactly (a consequence of the
definition of the ampere). The 2019 SI redefinition fixed the elementary
charge instead, making μ₀ a measured quantity with a tiny relative
uncertainty (≈ 1.6 × 10⁻¹⁰). This crate stores μ₀ as a measured CODATA
2022 value with its stated uncertainty, not as a defined-exact constant.
The catalog comment and citation note this historical change explicitly.

---

## 5. Catalog organization and module layout

### 5.1 Module structure

```
mathcore-constants/
├── Cargo.toml
├── LICENSE
├── README.md
├── CLAUDE.md
├── SPECIFICATION.md                    # this file
├── src/
│   ├── lib.rs                          # public re-exports + crate docs
│   ├── types.rs                        # ConstantSpec, Citation, CitationSource,
│   │                                   #   Uncertainty, Domain
│   ├── lookup.rs                       # lookup_constant, all_constants,
│   │                                   #   constants_by_domain
│   ├── catalog/
│   │   ├── mod.rs                      # master static slice + dispatch
│   │   ├── fundamental_exact.rs        # SpeedOfLight, PlanckConstant, ℏ,
│   │   │                               #   ElementaryCharge, BoltzmannConstant,
│   │   │                               #   AvogadroNumber
│   │   ├── fundamental_measured.rs     # G, α, ε₀, μ₀, ElectronChargeToMass
│   │   ├── particle_masses.rs          # ElectronMass, ProtonMass, NeutronMass
│   │   ├── astronomical.rs             # SolarMass, EarthMass, JupiterMass,
│   │   │                               #   LunarMass, SolarRadius, EarthRadius,
│   │   │                               #   SolarLuminosity, AU, LightYear, Parsec
│   │   ├── mathematical.rs             # Pi, E, EulerMascheroni, GoldenRatio
│   │   ├── chemical.rs                 # R, F, RydbergConstant,
│   │   │                               #   StefanBoltzmannConstant
│   │   └── nuclear_atomic.rs           # AtomicMassUnit, BohrRadius,
│   │                                   #   BohrMagneton, NuclearMagneton,
│   │                                   #   ComptonWavelength
│   └── wire.rs                         # ConstantSpecWire + serde impls
└── tests/
    ├── catalog_completeness.rs         # every ConstantId has a ConstantSpec
    ├── unit_coherence.rs               # ConstantSpec::unit matches expected dimension
    ├── citation_discipline.rs          # no empty citations, retrieval_year present
    ├── exact_serde_roundtrip.rs        # defined-exact values round-trip losslessly
    └── domain_coverage.rs              # every Domain has at least one entry
```

### 5.2 Static catalog

The catalog is a static `&'static [ConstantSpec]`. Each file of `catalog/`
defines its entries as one `const` each, and `catalog/mod.rs` lists them all in
one static array. Slices of the files could not be joined at compile time,
because `ConstantSpec` is not `Copy`. Lookup is O(1)
via a match on `ConstantId` (the compiler generates an efficient dispatch
for small enums; no runtime hash table needed).

```rust
pub fn lookup_constant(id: ConstantId) -> &'static ConstantSpec;
pub fn all_constants() -> &'static [ConstantSpec];
pub fn constants_by_domain(domain: Domain)
    -> impl Iterator<Item = &'static ConstantSpec>;
```

`ConstantId` is `#[non_exhaustive]`, so the match needs a wildcard arm. That
arm panics, in release builds too: a fallback value would be a wrong constant
without an error. The CI completeness test (§ 11.1) keeps every `ConstantId` of
the mathcore-units release this crate is built with away from it.

A consumer that must not panic, such as mathlex-eval, searches the slice
instead: `all_constants().iter().find(|spec| spec.id == id)` returns `None` for
a constant that has no entry.

---

## 6. Catalog entries

The unit column gives the stored slice (§ 2.1.1), without the `UnitId::` in
front of each name, and the unit it stands for.

### 6.1 Fundamental physical — defined-exact (SI 2019)

All entries: `domain: FundamentalPhysics`, `uncertainty: ExactByDefinition`,
`citation.source: DefinedExact`, `citation.retrieval_year: 2024`, except that
`ReducedPlanckConstant` is `DerivedExact`.
Reference for all: SI Brochure 9th edition, Table 1 (exact defining constants).

| ConstantId | display_symbol | value | unit |
|---|---|---|---|
| SpeedOfLight | c | 299 792 458 | `[(Meter, 1), (Second, -1)]` — m·s⁻¹ |
| PlanckConstant | h | 6.626 070 15 × 10⁻³⁴ | `[(Joule, 1), (Second, 1)]` — J·s |
| ReducedPlanckConstant | ℏ | h / (2 · π) (symbolic) | `[(Joule, 1), (Second, 1)]` — J·s |
| ElementaryCharge | e | 1.602 176 634 × 10⁻¹⁹ | `[(Coulomb, 1)]` — C |
| BoltzmannConstant | k_B | 1.380 649 × 10⁻²³ | `[(Joule, 1), (Kelvin, -1)]` — J·K⁻¹ |
| AvogadroNumber | N_A | 6.022 140 76 × 10²³ | `[(Mole, -1)]` — mol⁻¹ |

**Note on `ReducedPlanckConstant`:** `value` stores the symbolic
`Expression` for h/(2π), not a truncated float. The `unit` is identical to
`PlanckConstant` (Joule·second). A numeric evaluator resolves this to
≈ 1.054 571 817 × 10⁻³⁴ J·s. Storing symbolically keeps the exact relation
visible to the CAS.

**Note on `AvogadroNumber` unit:** mathcore-units has no `PerMole` unit. The
slice `[(Mole, -1)]` stands for mol⁻¹, and `unit_expression` returns
`UnitExpression::Unary { op: UnaryOp::Inv, child: Atom { id: Mole, prefix: None } }`.

### 6.2 Fundamental physical — measured (CODATA 2022)

All entries: `domain: FundamentalPhysics`, `citation.source: Codata2022`,
`citation.reference: "https://physics.nist.gov/cuu/Constants/ (CODATA 2022)"`,
`citation.retrieval_year: 2026`.

The values and relative uncertainties here, in § 6.3 and § 6.7, and for
`RydbergConstant` in § 6.6 were checked on 2026-12-22 against the NIST
listing of the 2022 adjustment
(<https://physics.nist.gov/cuu/pdf/all.pdf>).

| ConstantId | display_symbol | value | unit | uncertainty (relative) |
|---|---|---|---|---|
| GravitationalConstant | G | 6.674 30 × 10⁻¹¹ | `[(Meter, 3), (Kilogram, -1), (Second, -2)]` — m³·kg⁻¹·s⁻² | 2.2 × 10⁻⁵ |
| FineStructureConstant | α | 7.297 352 5643 × 10⁻³ | `[]` — dimensionless | 1.6 × 10⁻¹⁰ |
| VacuumPermittivity | ε₀ | 8.854 187 8188 × 10⁻¹² | `[(Farad, 1), (Meter, -1)]` — F·m⁻¹ | 1.6 × 10⁻¹⁰ |
| VacuumPermeability | μ₀ | 1.256 637 061 27 × 10⁻⁶ | `[(Henry, 1), (Meter, -1)]` — H·m⁻¹ | 1.6 × 10⁻¹⁰ |
| ElectronChargeToMass | e/m_e | 1.758 820 008 38 × 10¹¹ | `[(Coulomb, 1), (Kilogram, -1)]` — C·kg⁻¹ | 3.1 × 10⁻¹⁰ |

**Uncertainty encoding for `GravitationalConstant`:** stored as
`Uncertainty::Relative(Expression::Float(2.2e-5))` per CODATA's convention
of listing relative standard uncertainty u_r.

**VacuumPermittivity:** ε₀ is now a measured quantity (like μ₀) after the
2019 SI redefinition. Before 2019, ε₀ = 1/(μ₀ c²) exactly; now both ε₀
and μ₀ carry small measurement uncertainties propagated from the measured
fine-structure constant α.

**ElectronChargeToMass** stores the magnitude e/m_e. NIST lists the
quotient with the sign of the electron charge, −e/m_e =
−1.758 820 008 38 × 10¹¹ C·kg⁻¹.

**FineStructureConstant** has an empty unit (dimensionless). The
`domain: FundamentalPhysics` despite its dimensionless character because
it governs the strength of the electromagnetic interaction.

### 6.3 Particle masses

All entries: `domain: Atomic`, `citation.source: Codata2022`,
same reference URL and `retrieval_year` as § 6.2.

| ConstantId | display_symbol | value (kg) | unit | uncertainty (relative) |
|---|---|---|---|---|
| ElectronMass | m_e | 9.109 383 7139 × 10⁻³¹ | `[(Kilogram, 1)]` | 3.1 × 10⁻¹⁰ |
| ProtonMass | m_p | 1.672 621 925 95 × 10⁻²⁷ | `[(Kilogram, 1)]` | 3.1 × 10⁻¹⁰ |
| NeutronMass | m_n | 1.674 927 500 56 × 10⁻²⁷ | `[(Kilogram, 1)]` | 5.1 × 10⁻¹⁰ |

Uncertainties are stored as `Uncertainty::Relative(Expression::Float(x))`.

These three constants are also referenced by mathcore-units § 5.7 via
`Conversion::FromConstant` for the units `ElectronMass`, `ProtonMass`, and
`NeutronMass`. The `ConstantId` enum shares a name with the `UnitId` enum
for these entries; they live in separate namespaces (see mathcore-units § 4
for the ConstantId definitions and § 5.7 for the UnitId entries).

### 6.4 Astronomical

All entries: `domain: Astronomy`, `citation.retrieval_year: 2026`. The values
were checked against the sources below on 2026-12-23.

| ConstantId | display_symbol | value | unit | uncertainty | source |
|---|---|---|---|---|---|
| SolarMass | M_⊙ | 1.327 124 4 × 10²⁰ / G ≈ 1.988 410 × 10³⁰ | `[(Kilogram, 1)]` | Relative: 2.2 × 10⁻⁵ | Iau2015 |
| EarthMass | M_⊕ | 3.986 004 × 10¹⁴ / G ≈ 5.972 168 × 10²⁴ | `[(Kilogram, 1)]` | Relative: 2.2 × 10⁻⁵ | Iau2015 |
| JupiterMass | M_J | 1.266 865 3 × 10¹⁷ / G ≈ 1.898 125 × 10²⁷ | `[(Kilogram, 1)]` | Relative: 2.2 × 10⁻⁵ | Iau2015 |
| LunarMass | M_☾ | 1.230 003 71 × 10⁻² · 3.986 004 × 10¹⁴ / G ≈ 7.345 789 × 10²² | `[(Kilogram, 1)]` | Relative: 2.2 × 10⁻⁵ | Iau2009 |
| SolarRadius | R_⊙ | 6.957 × 10⁸ | `[(Meter, 1)]` | ExactByDefinition | Iau2015 |
| EarthRadius | R_⊕ | 6.3781 × 10⁶ | `[(Meter, 1)]` | ExactByDefinition | Iau2015 |
| SolarLuminosity | L_⊙ | 3.828 × 10²⁶ | `[(Watt, 1)]` | ExactByDefinition | Iau2015 |
| AstronomicalUnit | au | 1.495 978 707 × 10¹¹ | `[(Meter, 1)]` | ExactByDefinition | DefinedExact |
| LightYear | ly | 9.460 730 472 580 800 × 10¹⁵ | `[(Meter, 1)]` | ExactByDefinition | DefinedExact |
| Parsec | pc | 648 000 · au / π ≈ 3.085 677 581 491 × 10¹⁶ | `[(Meter, 1)]` | ExactByDefinition | DerivedExact |

**References:**

- `Iau2015`: IAU 2015 Resolution B3 (<https://arxiv.org/abs/1510.07674>). For the
  masses the reference also names G of CODATA 2022.
- `Iau2009`: Luzum et al. 2011, Table 1, Moon to Earth mass ratio
  1.230 003 71(4) × 10⁻² (<https://doi.org/10.1007/s10569-011-9352-4>). The
  reference also names Resolution B3 and G of CODATA 2022.
- AstronomicalUnit: IAU 2012 Resolution B2, au = 149 597 870 700 m exactly.
- LightYear: c times the Julian year of 365.25 × 86 400 s = 31 557 600 s.
- Parsec: IAU 2015 Resolution B2, 648 000/π au
  (<https://arxiv.org/abs/1510.06262>).

**Masses:** the unrounded form GM / G is stored, with the number G of § 6.2, as
the other derived constants are. The approximations in the table are for
reading only. A new value of G changes the masses with it.

**EarthRadius** is the nominal equatorial radius, which Resolution B3 prescribes
when none is specified, and which the unit `EarthRadius` of mathcore-units
means. The mean radius, 6.371 × 10⁶ m, is not in the resolution.

**Parsec** is stored in its symbolic form (MC-9).

These constants back the mathcore-units § 5.7 constants-as-units (e.g.,
`UnitId::SolarMass` has `Conversion::FromConstant { id: ConstantId::SolarMass }`).

### 6.5 Mathematical

All entries: `domain: Mathematics`, `citation.source: Mathematical`,
`uncertainty: ExactByDefinition`.

| ConstantId | display_symbol | display_name | value |
|---|---|---|---|
| Pi | π | Archimedes' constant | `Expression::Constant(MathConst::Pi)` |
| E | e | Euler's number | `Expression::Constant(MathConst::E)` |
| EulerMascheroni | γ | Euler–Mascheroni constant | `Expression::Constant(MathConst::EulerGamma)` |
| GoldenRatio | φ | golden ratio | `Expression::Constant(MathConst::Phi)` |

All four have an empty unit (dimensionless) and `retrieval_year: 2026`.
`citation.reference` is the NIST Digital Library of Mathematical Functions,
§ 3.12 (<https://dlmf.nist.gov/3.12>), for π, e and γ, and OEIS A001622
(<https://oeis.org/A001622>) for φ. The approximations below were checked
against them on 2026-12-23.

**Numeric approximations** (for documentation only; the stored value is
symbolic):
- π ≈ 3.141 592 653 589 793
- e ≈ 2.718 281 828 459 045
- γ ≈ 0.577 215 664 901 533
- φ = (1 + √5) / 2 ≈ 1.618 033 988 749 895

**v0.1.0 design decision for γ and φ** (see also § 16, MC-FLAG-2): whether
mathlex exposes `MathConst::EulerGamma` and `MathConst::Phi` symbolic atoms
is a mathlex-side dependency not yet confirmed. The pragmatic approach for
v0.1.0 is:
- `GoldenRatio` (φ): stored as `Expression::BinaryOp(Div, BinaryOp(Add,
  Integer(1), UnaryOp(Sqrt, Integer(5))), Integer(2))` — i.e. (1 + √5)/2 —
  because √5 is expressible in mathlex without a dedicated atom. This keeps
  the algebraic form exact and symbolic.
- `EulerMascheroni` (γ): stored as `Expression::Float` with the highest
  precision available (≥ 50 significant digits from a mathematical reference),
  with a catalog comment noting the limitation. If mathlex later exposes
  `MathConst::EulerGamma`, a compatible release replaces the float with
  the symbolic atom.
This is a pragmatic symbolic/numeric mix determined by what mathlex supports
today. The mc-12 requirement (symbolic storage for mathematical constants) is
met fully for π, e, and φ; partially met for γ pending mathlex atom support.

### 6.6 Chemical

All entries: `domain: Chemistry`, same reference URL and `retrieval_year` as
§ 6.2. The NIST listing marks R, F and σ as exact.

| ConstantId | display_symbol | display_name | value | unit | uncertainty | source |
|---|---|---|---|---|---|---|
| MolarGasConstant | R | molar gas constant | N_A · k_B (symbolic) | `[(Joule, 1), (Mole, -1), (Kelvin, -1)]` — J·mol⁻¹·K⁻¹ | ExactByDefinition | DerivedExact |
| FaradayConstant | F | Faraday constant | N_A · e (symbolic) | `[(Coulomb, 1), (Mole, -1)]` — C·mol⁻¹ | ExactByDefinition | DerivedExact |
| RydbergConstant | R_∞ | Rydberg constant | 1.097 373 156 8157 × 10⁷ | `[(Meter, -1)]` — m⁻¹ | Relative: 1.1 × 10⁻¹² | Codata2022 |
| StefanBoltzmannConstant | σ | Stefan–Boltzmann constant | (2π⁵ k_B⁴) / (15 h³ c²) (symbolic) | `[(Watt, 1), (Meter, -2), (Kelvin, -4)]` — W·m⁻²·K⁻⁴ | ExactByDefinition | DerivedExact |

**MolarGasConstant:** R = N_A · k_B. Both N_A and k_B are SI-2019 defined-exact;
therefore R is derived-exact. Stored symbolically as `Expression` referring
to the product of those two constants. Numeric value: 8.314 462 618 J/(mol·K).

**FaradayConstant:** F = N_A · e. Both defined-exact; therefore F is
derived-exact. Numeric value: 96 485.332 12 C/mol.

**StefanBoltzmannConstant:** σ = 2π⁵ k_B⁴ / (15 h³ c²). All input constants
are defined-exact; therefore σ is derived-exact. The symbolic form is
preferred for CAS fidelity. Numeric value: 5.670 374 419 × 10⁻⁸ W/(m²·K⁴).

**RydbergConstant:** a measured value (not exact). CODATA 2022 relative
uncertainty ≈ 1.1 × 10⁻¹².

### 6.7 Nuclear and Atomic

All entries: `domain: Nuclear` (for AtomicMassUnit, ComptonWavelength,
NuclearMagneton) or `domain: Atomic` (for BohrRadius, BohrMagneton).
`citation.source: Codata2022` for all; same reference URL and
`retrieval_year` as § 6.2.

| ConstantId | display_symbol | display_name | value | unit | uncertainty (relative) |
|---|---|---|---|---|---|
| AtomicMassUnit | u | unified atomic mass unit | 1.660 539 068 92 × 10⁻²⁷ | `[(Kilogram, 1)]` | 3.1 × 10⁻¹⁰ |
| BohrRadius | a_0 | Bohr radius | 5.291 772 105 44 × 10⁻¹¹ | `[(Meter, 1)]` | 1.6 × 10⁻¹⁰ |
| BohrMagneton | μ_B | Bohr magneton | 9.274 010 0657 × 10⁻²⁴ | `[(Joule, 1), (Tesla, -1)]` — J·T⁻¹ | 3.1 × 10⁻¹⁰ |
| NuclearMagneton | μ_N | nuclear magneton | 5.050 783 7393 × 10⁻²⁷ | `[(Joule, 1), (Tesla, -1)]` — J·T⁻¹ | 3.1 × 10⁻¹⁰ |
| ComptonWavelength | λ_C | Compton wavelength | 2.426 310 235 38 × 10⁻¹² | `[(Meter, 1)]` | 3.1 × 10⁻¹⁰ |

**AtomicMassUnit:** also called the dalton (Da). Defined as 1/12 the mass of
a carbon-12 atom at rest; this is a measured value (the proton mass in atomic
mass units is not exactly 1). The `display_symbol` is `u`; alias `Da` is
registered in the catalog comment but display_symbol is `u` per IUPAC.
This constant backs `UnitId::AtomicMassUnit` via
`Conversion::FromConstant { id: ConstantId::AtomicMassUnit }` in
mathcore-units § 5.7.

---

## 7. Source discipline

Every `ConstantSpec` must satisfy all of the following before the catalog
is frozen:

1. `citation.source` is a non-`UserProvided` variant.
2. `citation.reference` is non-empty and resolves to an accessible
   authoritative source (a NIST DOI, IAU resolution URL, standard
   mathematical reference, or SI Brochure section).
3. `citation.retrieval_year` is the year the value was last verified
   against the source.
4. For `Codata2022`, `Iau2015` and `Iau2009` entries, the number of
   significant digits of every published number in `value` matches the number of digits published by the source
   (no silent truncation).
5. The `uncertainty` variant matches the source's classification:
   - Source says "exact" or "by definition" → `ExactByDefinition`
   - Source gives a standard uncertainty in the same unit → `Standard`
   - Source gives a relative standard uncertainty u_r → `Relative`
   - Value derived from a measured constant → `Relative`, stated in § 6

The citation discipline test (§ 11) enforces rules 1–3 at compile time via
const assertions where possible and at test time otherwise.

When CODATA 2026 (or a later revision) is published, values may be updated:
this is a compatible release (§ 13). The citation source adds a
`Codata2026` variant at that point (it does not replace `Codata2022` —
both variants remain so consumers can detect which edition a value came from).

---

## 8. Uncertainty model

### 8.1 Scope within this crate

Uncertainty is stored as metadata. This crate:
- Records whether a constant is exact, and if not, what the standard or
  relative uncertainty is.
- Does **not** propagate uncertainty through expressions.
- Does **not** implement interval arithmetic.
- Does **not** correlate uncertainties between constants.

### 8.2 Interpretation

`Uncertainty::Standard(x)` means: the value's 68% confidence interval is
(value − x, value + x), where x is in the same unit as `ConstantSpec::value`.
`Uncertainty::Relative(x)` means: the standard deviation equals x · value,
dimensionlessly. A consumer wanting a 95% interval multiplies the standard
uncertainty by a coverage factor (typically 2 for near-Gaussian distributions
with sufficient degrees of freedom).

### 8.3 Interaction with symbolic values

For `ReducedPlanckConstant`, `MolarGasConstant`, `FaradayConstant`,
`StefanBoltzmannConstant`, and `Parsec`, the value is stored symbolically and
the uncertainty is `ExactByDefinition`. A numeric evaluator resolves the
symbolic expression to a floating-point number; any rounding introduced at
that step is an evaluator artefact, not a physical uncertainty.

The four masses of § 6.4 are symbolic too, but not exact: they contain the
measured G and carry its relative uncertainty.

### 8.4 Propagation is deferred

No crate of the family propagates uncertainty yet. Two have it in their designs,
for later releases:

- **mathlex-eval** owns numeric propagation: the uncertainty of an evaluated
  result. Planned for its 0.3.0; until then it ignores the field.
- **thales** may add symbolic propagation: an uncertainty expression built from
  partial derivatives. Deferred to its 0.11.0, together with mathlex-eval.

mathcore-unitalg does not take part. Neither plan changes what is stored here in
0.1.0.

What they will find missing is correlation. The catalog gives each uncertainty
on its own, although many are correlated: ε₀ and μ₀ through α, for example, and
the masses of § 6.4 through G. Covariance data would be an addition to this crate, to be specified
when one of the two needs it. A consumer that propagates on its own before then
has to treat these correlations itself.

---

## 9. Public API

```rust
/// Returns the ConstantSpec for the given id.
/// Panics if the id has no catalog entry (§ 5.2).
/// All ConstantId variants are guaranteed to have entries in v0.1.0 (MC-1).
pub fn lookup_constant(id: ConstantId) -> &'static ConstantSpec;

/// Returns all catalog entries as a static slice.
/// Order is unspecified; do not rely on index position.
pub fn all_constants() -> &'static [ConstantSpec];

/// Returns an iterator over entries belonging to the given domain.
/// Borrows from the static catalog — zero allocation.
pub fn constants_by_domain(domain: Domain)
    -> impl Iterator<Item = &'static ConstantSpec>;
```

Re-exports from mathcore-units so callers need only one import for
constants work:

```rust
pub use mathcore_units::{ConstantId, UnitExpression, UnitId};
```

The `Domain`, `Uncertainty`, `Citation`, `CitationSource`, and `ConstantSpec`
types are defined in this crate and publicly exported from the crate root.

---

## 10. Wire format

### 10.1 Feature flag

Serde support is opt-in:

```toml
[features]
default = ["std"]
std = ["mathcore-units/std", "serde?/std"]
serde = ["dep:serde", "mathcore-units/serde"]
```

The `serde` feature turns on that of mathcore-units, whose types are part of
the wire form. mathcore-units and serde are both declared with
`default-features = false`; otherwise a build without `std` would still pull it
in. serde needs its features `derive` and `alloc`.

### 10.2 Wire types

`ConstantSpec` and `Citation` hold `&'static` data, which cannot be
deserialized. Two types own the serialized form:

```rust
#[cfg(feature = "serde")]
#[derive(Debug, Clone, serde::Serialize, serde::Deserialize)]
#[serde(deny_unknown_fields)]
pub struct ConstantSpecWire {
    pub id: ConstantId,
    pub value: Expression,
    pub unit: UnitExpression,   // from ConstantSpec::unit_expression
    pub uncertainty: Option<Uncertainty>,
    pub citation: CitationWire,
    pub domain: Domain,
    pub display_symbol: String,
    pub display_name: String,
}

#[cfg(feature = "serde")]
#[derive(Debug, Clone, serde::Serialize, serde::Deserialize)]
#[serde(deny_unknown_fields)]
pub struct CitationWire {
    pub source: CitationSource,
    pub reference: String,
    pub retrieval_year: u16,
}

#[cfg(feature = "serde")]
impl From<&ConstantSpec> for ConstantSpecWire { ... }
```

The rules are those of mathcore-units § 7:

- A struct is a plain object of its fields, without an envelope.
- An enum without data is a string, the variant name: `ConstantId`, `Domain`
  and `CitationSource`.
- An enum that carries data uses `tag = "kind", content = "value"`:
  `Uncertainty` here, `UnitExpression` in mathcore-units.
- An unknown or repeated field is an error.

### 10.3 JSON example

```json
{
  "id": "SpeedOfLight",
  "value": { "kind": "Integer", "value": "299792458" },
  "unit": {
    "kind": "Binary",
    "value": {
      "op": "Div",
      "left": {"kind": "Atom", "value": {"id": "Meter"}},
      "right": {"kind": "Atom", "value": {"id": "Second"}}
    }
  },
  "uncertainty": { "kind": "ExactByDefinition" },
  "citation": {
    "source": "DefinedExact",
    "reference": "SI Brochure 9th ed., Table 1",
    "retrieval_year": 2024
  },
  "domain": "FundamentalPhysics",
  "display_symbol": "c",
  "display_name": "speed of light in vacuum"
}
```

A `prefix` of `None` is left out, as mathcore-units prescribes. The form of
`value` is provisional until its type is settled (MC-FLAG-5).

### 10.4 Stability

Wire format is stable for v0.x. An older reader rejects a variant added later,
in `CitationSource` as in `ConstantId`, so the reading side must be at least as
new as the writing side, as in mathcore-units § 7.

---

## 11. Test strategy

### 11.1 Catalog completeness

```rust
// tests/catalog_completeness.rs
#[test]
fn every_constant_id_has_exactly_one_spec() {
    for &id in ConstantId::ALL {
        assert_eq!(lookup_constant(id).id, id);
    }
    assert_eq!(all_constants().len(), ConstantId::ALL.len());
}
```

`ConstantId::ALL` is generated together with the enum in mathcore-units, so it
cannot miss a variant. A `ConstantId` without an entry makes this test fail when
it runs. It cannot be a compile error: the enum is `#[non_exhaustive]`, and a
match in this crate needs a wildcard arm.

### 11.2 Unit coherence

For each `ConstantSpec`, the test verifies that the dimension of `unit` matches
the physical dimension of the constant, which a table in the test states. Example:

- SpeedOfLight → dimension: Length·Time⁻¹
- PlanckConstant → dimension: Length²·Mass·Time⁻¹ (= J·s)
- AvogadroNumber → dimension: Amount⁻¹
- FineStructureConstant → dimension: empty (dimensionless)

The dimension of the slice is the sum, over its entries, of the exponent times
the dimension of `mathcore_units::catalog::lookup(id)`. The test adds these up
itself and does not need unitalg.

The same file checks the three rules of § 2.1.1, and compares
`unit_expression` with a tree written by hand for one constant of each shape:
quotient, product, reciprocal, single unit, power and dimensionless.

### 11.3 Citation discipline

```rust
#[test]
fn no_empty_citations() {
    for spec in all_constants() {
        assert!(!spec.citation.reference.is_empty(),
            "{:?} has empty citation reference", spec.id);
        assert!(spec.citation.retrieval_year >= 2019,
            "{:?} has implausibly old retrieval year", spec.id);
    }
}
```

### 11.4 Defined-exact serde round-trip

For every constant with `Uncertainty::ExactByDefinition`, serialize via
`ConstantSpecWire` and deserialize; assert the value round-trips exactly
(no floating-point drift for integer or symbolic values).

### 11.5 Domain coverage

Every `Domain` variant has at least one catalog entry. This catches
accidental domain reclassifications that empty a category.

### 11.6 Constants-as-units coherence

For every `UnitId` in mathcore-units § 5.7 that uses
`Conversion::FromConstant { id }`, verify that
`lookup_constant(id)` succeeds and that the constant's unit dimension
matches the unit's dimension in the mathcore-units catalog. This test
lives here, in `tests/unit_coherence.rs`: this crate depends on
mathcore-units, and the reverse would be a cycle.

---

## 12. Crate layout

See § 5.1 for the full directory tree.

Feature flags:

```toml
[features]
default = ["std"]
std = ["mathcore-units/std", "serde?/std"]
serde = ["dep:serde", "mathcore-units/serde"]
```

`no_std + alloc`: when `std` is not enabled, `Box` and `String` come from
`alloc`. The static catalog itself uses only
`&'static [ConstantSpec]` and `&'static str`, which require neither
`std` nor `alloc`. The `alloc` crate is required only for
the wire types (owned Strings) and for `unit_expression`, whose result
holds boxes. `constants_by_domain` scans the slice and allocates nothing.

---

## 13. Versioning

The rules are those of mathcore-units § 9. They follow Cargo, for which 0.1 and
0.2 are incompatible: while the crate is at 0.x, a compatible change ships as
0.1.z and a breaking one as 0.(y+1).0, coordinated with thales.

| Change | Release |
|---|---|
| A `ConstantSpec` entry for a new `ConstantId` | compatible |
| A variant of `CitationSource` or `Domain` | compatible; both are `#[non_exhaustive]` |
| A field of `ConstantSpec`, which is `#[non_exhaustive]` too | compatible if it stays out of `ConstantSpecWire`; on the wire it is breaking, because an older reader refuses an unknown field |
| A measured value taken from a newer edition of its source | compatible; named in the changelog |
| A wrong digit, unit, uncertainty or citation | compatible; named in the changelog |
| Renaming or removing a variant or a field, or changing the type of a field | breaking |
| A variant of `Uncertainty` | breaking; consumers must handle every case |
| Any change of the wire format other than an added variant | breaking |
| Moving to an incompatible release of mathcore-units | breaking; its types are part of this API |

**Following mathcore-units.** The two crates have their own version numbers, and
these need not match. This crate requires the release of mathcore-units it was
built with, or a later compatible one. When mathcore-units adds a `ConstantId`,
it is released first; this crate follows in the same release window with the
entry, and raises its requirement to that release.

Between the two releases, a program can hold a `ConstantId` that this crate does
not know, and `lookup_constant` panics on it (§ 5.2). An incomplete catalog is
not a valid release state: the completeness test (§ 11.1) fails when run against
the newer mathcore-units.

---

## 14. Requirements summary (MC-1..MC-N)

| ID | Requirement | Severity |
|---|---|---|
| MC-1 | Every `ConstantId` variant from mathcore-units § 4 has exactly one `ConstantSpec` entry in the catalog | Blocker |
| MC-2 | `ConstantSpec` carries id, value (Expression), unit (constant slice of `(UnitId, i32)`, read as a `UnitExpression` through `unit_expression`), uncertainty (Option), citation, domain, display_symbol, display_name | Blocker |
| MC-3 | `Citation` carries source (CitationSource), reference (non-empty &'static str), retrieval_year (u16) | Blocker |
| MC-4 | `Uncertainty` has three variants: ExactByDefinition, Standard(Expression), Relative(Expression) | Blocker |
| MC-5 | `lookup_constant(ConstantId) -> &'static ConstantSpec` is the single lookup function; O(1) dispatch. A consumer that must not panic searches `all_constants()` (§ 5.2) | Blocker |
| MC-6 | `all_constants() -> &'static [ConstantSpec]` returns the complete static catalog slice | Required |
| MC-7 | `constants_by_domain(Domain) -> impl Iterator<Item = &'static ConstantSpec>` with zero allocation | Required |
| MC-8 | SI-2019 defined-exact constants use `Uncertainty::ExactByDefinition` and `CitationSource::DefinedExact` | Blocker |
| MC-9 | Derived-exact constants (R, F, σ, ℏ, Parsec) store symbolic `Expression` values and `DerivedExact` source | Required |
| MC-10 | Measured constants store CODATA 2022 values, and the masses of § 6.4 GM / G, with full stated significant digits and matching `Uncertainty::Standard` or `Uncertainty::Relative` | Blocker |
| MC-11 | Every `ConstantSpec` has a non-empty citation reference and a `retrieval_year >= 2019`; enforced by CI test | Blocker |
| MC-12 | Mathematical constants (Pi, E, EulerMascheroni, GoldenRatio) stored as symbolic `Expression` atoms, not truncated floats | Blocker |
| MC-13 | `no_std + alloc` support: static catalog requires neither; owned types require only `alloc` | Required |
| MC-14 | Serde opt-in via `serde` feature; `ConstantSpecWire` and `CitationWire` own the serialized form; wire format stable for v0.x | Required |
| MC-15 | Serde wire format follows mathcore-units § 7: structs are plain objects, enums without data are strings, enums with data use `tag = "kind", content = "value"`, unknown fields are errors | Required |
| MC-16 | VacuumPermeability stored as measured (not exact) with CODATA 2022 value and note on SI-2019 shift | Blocker |
| MC-17 | Catalog completeness CI test iterates over `ConstantId::ALL`; fails on a missing entry | Blocker |
| MC-18 | Unit coherence CI test: each `ConstantSpec::unit` dimension matches the constant's physical dimension, and the slice obeys § 2.1.1 | Required |
| MC-19 | Constants-as-units coherence: every `Conversion::FromConstant { id }` in mathcore-units maps to a valid `ConstantSpec` entry | Required |
| MC-20 | Domain tag for every constant documented in § 6; no domain left empty (enforced by domain-coverage test) | Required |
| MC-21 | `ConstantId` and `UnitId` re-exported from crate root so callers need only one import | Required |
| MC-22 | Adding a new CODATA edition (e.g., Codata2026) adds a new `CitationSource` variant; old edition variant is retained | Required |

---

## 15. Resolved decisions

Decisions confirmed during spec review (2026-04-22):

1. **`Expression` as value type, not `f64`.** Exact constants lose no
   precision; symbolic derivations (ℏ, R, F, σ, Parsec) preserve their
   algebraic form; mathematical constants stay irrational. A plain `f64`
   would require truncation comments everywhere and break the CAS's
   symbolic pipeline.

2. **`ConstantId` stays in mathcore-units.** The enum must be accessible
   to mathcore-units's `Conversion::FromConstant` without importing
   mathcore-constants (which would create a circular dependency). Values
   live in mathcore-constants; identifiers live in mathcore-units.
   See mathcore-units SPECIFICATION.md § 4.

3. **No `Conversion::Expression` in mathcore-units.** The escape hatch was
   dropped in mathcore-units (see its resolved decision 5). This does not
   affect mathcore-constants; `ConstantSpec::value` is an `Expression`
   internally but mathcore-units never touches it.

4. **Uncertainty is metadata, never propagated here.** Propagation belongs
   in mathlex-eval or thales, where the computational graph is available.
   Both have deferred it (§ 8.4).
   Storing uncertainty alongside the constant is the minimal useful
   contract.

5. **Symbolic values for derived-exact constants.** Storing R = N_A · k_B
   symbolically (rather than numerically) means a future change to either
   input constant automatically updates the derived constant when the CAS
   evaluates the expression. It also keeps the derivation self-documenting
   in the catalog source.

6. **IAU nominal values are exact by IAU resolution.** SolarRadius, EarthRadius
   and SolarLuminosity carry `ExactByDefinition`. The masses are not nominal
   values: they are GM / G with the uncertainty of G (corrected 2026-12-23,
   issue 4; the draft cited the resolution for masses it does not contain).

7. **CODATA 2022 is the current edition.** When CODATA 2026 is published
   a new `CitationSource::Codata2026` variant is added; the 2022 variant
   is retained. Consumers can query which edition sourced a given constant.

8. **`ConstantSpecWire` for serde, not direct derive on `ConstantSpec`.**
   `ConstantSpec` holds `&'static str`; serde-deriving on it forces lifetime
   annotations throughout wire code. `ConstantSpecWire` owns Strings and
   derives cleanly. `Citation` has the same problem and gets `CitationWire`.

9. **`constants_by_domain` is zero-allocation.** The iterator is a filtered
   scan of the static slice. No `Vec` allocation at call time. Consumers
   who need a collected result call `.collect()` themselves.

10. **No Planck units in v0.1.0.** Planck length, Planck time, and Planck
    mass are deferred. They require consistent handling of dimensional
    reductions (Planck units are combinations of G, ℏ, c, k_B) and belong
    in a future catalog addition once the symbolic simplification in thales
    is stable enough to validate them.

Decision of 2026-12-23, after mathcore-units was frozen (issue 5):

11. **The unit is stored as a constant slice**, `&'static [(UnitId, i32)]`, and
    read through `unit_expression`. A compound `UnitExpression` cannot be part
    of a `static`. The sample compiled for it is on issue 5.
12. **Versions follow the rules of mathcore-units** (§ 13), replacing a table
    that shipped additions as minor releases. At 0.x Cargo treats those as
    incompatible, and consumers would hold two different `ConstantSpec` types.
13. **Nothing is offered to Swift in 0.1.0** (§ 1.2).

---

## 16. Flagged issues

### MC-FLAG-1: `ConstantSpec::unit` field type — RESOLVED

**Resolution (2026-12-23):** a single `UnitId` cannot express a compound unit,
and a `UnitExpression` cannot be stored in the static catalog. The field is a
constant slice, and `unit_expression` exposes the `UnitExpression` that
mathcore-units § 4 requires (§ 2.1.1). This replaces the resolution of
2026-04-22, which typed the field itself as `UnitExpression`.

### MC-FLAG-2: mathlex `Expression` symbolic atom coverage for γ and φ — OPEN

The spec stores `Pi`, `E`, `EulerMascheroni`, and `GoldenRatio` as
`Expression::Constant(MathConst::...)` (or equivalent mathlex symbolic atom
form). Whether mathlex's `Expression` type exposes `MathConst::EulerGamma`
and `MathConst::Phi` variants (in addition to π and e) is not confirmed.

**v0.1.0 pragmatic design decision** (see also § 6.5): the catalog implements
a symbolic/numeric mix based on what mathlex supports today:
- `GoldenRatio` (φ): stored symbolically as (1 + √5)/2 — exact algebraic
  form, expressible in mathlex without a dedicated atom.
- `EulerMascheroni` (γ): stored as `Expression::Float` with ≥ 50 significant
  digits, with a catalog comment noting the limitation. Upgraded to a symbolic
  atom once mathlex exposes `MathConst::EulerGamma`.

MC-12 (symbolic storage for mathematical constants) is fully met for π, e,
and φ; partially met for γ pending mathlex atom support. This issue remains
open as a mathlex-side dependency to track.

### MC-FLAG-3: `ConstantId::AstronomicalUnit`, `LightYear`, `Parsec` — RESOLVED

**Resolution (2026-04-22):** The dual appearance of `AstronomicalUnit`,
`LightYear`, and `Parsec` in both `UnitId` and `ConstantId` is intentional
by design. mathcore-units § 4 documents this explicitly:
- As `UnitId`: user writes `5 ly` — unit context, scale factor embedded
  in the catalog as `Linear { scale }`.
- As `ConstantId`: user writes `c · t / lightyear` — main-expression
  context, where the quantity is a named physical distance constant.
The two use cases are disjoint; the split keeps mathcore-units pure-data and
mathcore-constants free to evolve its value schema independently. No
asymmetry exists; the `UnitId` side does not use `Conversion::FromConstant`
for these three precisely because the scale factor is exact and baked in
directly, which is the more efficient representation for the unit catalog.
No change is needed.

### MC-FLAG-4: `VacuumPermeability` — CODATA 2022 value confirmation — RESOLVED

**Resolution (2026-12-22):** the CODATA 2022 value is
μ₀ = 1.256 637 061 27(20) × 10⁻⁶ N·A⁻² (equivalently H·m⁻¹), relative
standard uncertainty 1.6 × 10⁻¹⁰, per the NIST listing
(<https://physics.nist.gov/cuu/pdf/all.pdf>). The digits drafted earlier
came from the 2018 adjustment. The same check corrected the other measured
CODATA entries of § 6.2, § 6.3, § 6.6 and § 6.7. No further action required.

### MC-FLAG-5: the type of `ConstantSpec::value` — OPEN

This document stores values as `mathlex::Expression`, but the crate has no
mathlex dependency, and mathlex plans to depend on this crate, which would be a
cycle. An `Expression` that holds a `Box` could not be part of the static catalog
either, for the reason given in § 2.1.1. The type is to be chosen together with
mathlex and mathlex-eval
(<https://github.com/ChrisGVE/mathcore-unitalg/issues/2>). Until then every use
of `Expression` here, in `value` and in `Uncertainty`, is provisional.
