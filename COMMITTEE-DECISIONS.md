# CPEX-0045 v3 — Committee Decision Register

Tracks decisions the CGNS Steering Committee needs to make on the v3 amendment, so they
can be put on a meeting agenda and worked through systematically rather than rediscovered
from review threads.

Not part of the published spec. `CPEX-0045-high-order-interpolation.tex` remains the source
of truth for normative text; this file records *what still needs deciding* and *what was
decided during review*.

The register is organised as follows.

- **A. Open decisions** — need a committee call before the amendment is final. Agenda items.
- **B. Ballot items** — the `[NEW]` change-list entries, which require a vote regardless of
  whether anyone has objected to them.
- **C. Decisions taken during review** — settled in the draft; recorded so the committee can
  ratify or reopen, not re-litigate silently.
- **D. Closed** — resolved, kept for the audit trail.

Status values: `OPEN`, `NEEDS-VOTE`, `DECIDED`, `CLOSED`.

Open items carry **no recommendation**. Where the draft already implements one of the options,
that is a *placeholder* — chosen so the document stays internally consistent while the question
is open — and is not advocacy. The 2026-08-04 agenda follows the same convention.

Implementation effort is not a decision factor. Nothing in CPEX-45 has been released, so no
option is constrained by shipped code or archival files.

Note that the placeholder framing does not fully succeed: the first reviewer to respond read it
as an "implicit recommendation". Recording which option the draft implements appears to be
unavoidably suggestive, so treat concurrence with a draft position as weaker evidence than an
independently reasoned answer.

---

## A. Open decisions

*None open. D-01 through D-04 were settled at the 2026-08-04 Steering Committee meeting
(section D). The three questions raised by the 2026-12-05 technical review were researched
and decided in the draft; they are recorded as C-14 to C-16 and go to the vote as v4 items
34 and 35 and as part of item 33.*

---

## B. Ballot items (`[NEW]` — require a vote)

Six wire-format additions. Each needs a motion; D-01 and D-02 (section D, decided
2026-08-04) determine the final wording of B-1 and B-2 respectively.

- **B-1** — `LagrangeControlPointDistribution_t` enum.
  Wording contingent on **D-01**.
- **B-2** — `GridLocation_t` enumerator `InterpolationPoints` (value 9).
  Name contingent on **D-02**; reclassified from `[CLARIFICATION]`, see **C-01**.
- **B-3** — Mandatory coordinate normalisation for Cartesian modal, with normative
  `CharacteristicLength` encoding (isotropic rank-1 / per-axis rank-2).
  Both encodings ship on `CPEX45_high_order_wip`.
- **B-4** — Mid-Level Library API: full C and Fortran 2003 interface. New normative section.
- **B-5** — SIDS File Mapping: on-disk shapes, data types, DOF ordering. New normative section.
- **B-6** — Implementation Specification: order limits, validation, error codes, defaults.
  New normative section.

**Reviewer position (2026-07-30, Tobias Leicht).** Would vote yes on all six. One reviewer, not
a quorum — the motions still stand.

The four `[CLARIFICATION]` items (`InterpolationOrders` encoding; `CharacteristicLength` is
metadata not a field; element-tag normalisation; practical order ceiling of the monomial
bases) assert no semantic change to the approved v2 standard and should not need separate
motions — but the committee may want to confirm that characterisation, since C-01 shows one
item was previously mislabelled.

---

## C. Decisions taken during review

### C-01 — `InterpolationPoints` reclassified `[CLARIFICATION]` → `[NEW]`

`DECIDED` (commit `3925f57`). It adds a `GridLocation_t` enumerator and moves the
field-array sizing rule away from the `CellCenter` that v2's own text specified, so it is a
wire-format change and needs a vote like the other new items. Reviewers working from an
Overleaf snapshot older than `3925f57` will still see it as `[CLARIFICATION]`.

### C-02 — Amendment status corrected to "pending Steering Committee vote"

`DECIDED` (commit `3925f57`). The document previously showed SIDS/Filemap/MLL as accepted
while also carrying an unsigned motion and vote block. A proposal cannot be both accepted
and awaiting a vote. All three tracks now read "v2 accepted; v3 amendment pending Steering
Committee vote", with the reference implementation branch listed separately.

### C-03 — Reader validation must not reject `LagrangeControlPointDistribution`

`DECIDED` (editorial, no vote). The reader-validation rule required rejecting any
`DataArray_t` child of `ElementInterpolation_t` / `SolutionInterpolation_t` not named
`LagrangeControlPoints` or `MonomialCoefficients`. Since
`LagrangeControlPointDistribution` *is* a `DataArray_t<Character>`, the rule as written
obliged a conforming reader to reject the very node the spec required. Added to the
allowed-names list.

**This was a document-only defect.** `cgns_internals.c` already accepted the attribute name
in both the element and solution paths, so no reader was ever actually affected — the spec's
validation list had fallen behind the implementation, not the reverse.

### C-04 — `cgnscheck` no longer errors on a missing distribution

`DECIDED` (implementation, follows from the D-01 draft position; commit `b2ca56f` on
`CPEX45_high_order_wip`). `cgnscheck` raised an error under `-s` when
`LagrangeControlPointDistribution` was absent from a `ParametricLagrange` node, and otherwise
warned that "readers will have to assume a default distribution" — both contradicting the
revised text. Replaced in the `ElementInterpolation_t` and `SolutionInterpolation_t` paths
with a single level-2 warning stating the attribute is recommended and the basis is taken
from the coordinates. `cgnscheck -s` on `high_order.cgns` went from 1 error to 0; the 8
high-order, modal and characteristic-length tests pass.

**Both gaps recorded here are now closed** (verified 2026-08-06 against
`work/cgns.develop`). The coordinates-versus-distribution consistency check is
implemented in `cgnscheck.c`: `ho_gen_1d` generates the `Equidistant`,
`GaussLobattoLegendre` and `GaussLegendre` families, the Warburton construction
covers `WarpAndBlend` on `TRI` and `TETRA` with the tabulated blending
parameters, and comparison runs at `HO_DIST_TOL = 1.0e-8`. The attribute is also
exercised — `test_distribution.c`, with `cgnscheck` fixtures including
`test_dist_match.cgns`. The spec no longer asserts behaviour that does not exist,
so neither implementing it nor withdrawing the sentence is outstanding.

**Design clarification (2026-08-04, prompted by Tobias Leicht).** Tobias asked whether this
check faces the same obstacle as D-04's deferred lattice helper — both need "node generation for
the named families," and D-04 was deferred specifically because the library holds neither the
coordinates nor the node ordering. The connection is sharp but the two problems are not the same
size. D-04's helper must return a specific point at a specific array index, so a caller can match
it against a specific field-array degree of freedom — that needs the full canonical per-family
node *ordering*, which is a transcription from the SIDS figures and exactly the kind of table
that would be worse wrong than absent. This check only needs to verify that the *stored set* of
coordinates matches the *generated set* implied by the named distribution, which needs only the
1D root-generation formulas (tensor-producted per direction for `QUAD`/`HEXA`) or the
`WarpAndBlend` algorithm for simplices — self-contained numerical computations, not a
transcription — compared via nearest-neighbour bijection rather than index-by-index. Spec text
added at §Lagrange Control Point Distribution making the permutation-invariance requirement
explicit, so a future implementer isn't blocked on the ordering question D-04 raised. At $p \le
2$ several named distributions coincide exactly, so the check is inherently non-discriminating
at low degree independent of implementation — expected, not a defect.

If the committee chooses option 2 or 3 under D-01, this change must be revisited.

---

### C-05 — Mesh interpolation restricted to nodal; element-side modal API removed

`DECIDED` (editorial, no vote; spec `66e9742`). Review asked why `ElementInterpolation_t` had a
`MonomialCoefficients` child when the v2 principles restrict mesh geometry to control points.
It should not have. The third v2 principle states that the mesh is always defined by control
points in parametric space, and the second offers the three-way choice for the *solution*
interpolation. Allowing modal geometry would also have required changing the element
connectivity description, which v2 explicitly set out to preserve.

An `ElementInterpolation_t` now carries no `MonomialCoefficients`, and its interpolation type is
either `ParametricLagrange` or `IsoParametric`. Removed across thirteen spec sites, and from the
implementation on `CPEX45_high_order_wip`: `cg_element_monomial_size` and
`cg_element_interpolation_coefficients_{read,write}` in `cgnslib.h`/`cgnslib.c` and the Fortran
bindings, the `monomialCoeff` field on the element struct, the reader branch in
`cgns_internals.c` (which now rejects the child by name), and the element-modal tests.

Two notes from the implementation pass. `test_modal_interpolation.c` had a `test_cartesian_modal`
case writing `CartesianMonomialsPascal` onto an `ElementInterpolation_t` — a combination the
document forbade *before* this change, so the suite was exercising something already invalid.
Deleting it removes the only Cartesian-modal round-trip coverage in the tree; a solution-side
replacement is worth adding. And no test asserted the element-modal path was rejected, so the
new rejection is unexercised.

### C-06 — `cg_element_interpolation_points_read` keeps returning `CG_NODE_NOT_FOUND` for `IsoParametric`

`DECIDED` (design, no vote). Review asked whether returning `CG_NODE_NOT_FOUND` was a needless
implementation choice, given the call could return the convention points as a convenience.

It is deliberate, for a reason the draft had not stated: the return value distinguishes a file
that recorded its own control-point distribution from one that did not. A writer storing
`LagrangeControlPoints` may place them anywhere unisolvent — GLL, say — whereas `IsoParametric`
means the equidistant lattice of the standard layout.

**Correction (2026-08-01).** That rationale was overstated on first writing. It claimed
synthesising points would erase a distinction the caller needs, but the interpolation type is
separately available from `cg_element_interpolation_type_read`, so `CG_NODE_NOT_FOUND` is not
the only signal and nothing would be erased. What actually justifies the current behaviour is
narrower: for a mesh `IsoParametric` node no control points are stored *anywhere in the file*,
so a points read has nothing to return and consistency with "a read call reports what the file
contains" is the only argument in play. See **C-07** for the solution-side case, where that
argument does not hold at all.

The reviewer's underlying need is nonetheless real, and wider than the read call: verified
2026-07-31, the library has no route to those coordinates at all. `cg_npe_ho`,
`cg_element_dimension`, `cg_element_basic_element_type` and
`cg_element_lagrange_interpolation_size` are all file-independent element-type queries, but none
returns locations, and neither does anything else. What resolves it is that the locations are not
implementation-defined: they are the equidistant lattice on the element's reference domain in the
standard node order, both normative in §Standard Coordinate Systems, so a reader reconstructs
them from the element type alone. The spec now says so at the point of confusion, and records a
convenience helper returning that lattice as a candidate addition — deliberately not a
requirement, since the library currently holds neither the coordinates nor the high-order node
ordering in any form, and a wrong table would be worse than none.

### C-07 — `cg_solution_interpolation_points_read` now resolves the `IsoParametric` reference

`DECIDED` (design, no vote). Review made the same objection about the *solution* side and added
the decisive detail: for an `IsoParametric` solution the point distribution "exists directly or
indirectly in the `ElementInterpolation` node". That is correct, and it makes the solution case
materially different from C-06.

An `IsoParametric` solution takes the mesh basis, and the spec already requires the referenced
`ElementInterpolation_t` to exist in the family. So the points *are* in the file, one documented
indirection away, and the indirection is what `IsoParametric` means. Returning
`CG_NODE_NOT_FOUND` when the answer is retrievable was unhelpful, and the C-06 argument — that a
read call reports what the file contains — does not apply, because the file does contain them.

`cg_solution_interpolation_points_read` therefore resolves the reference and returns the
referenced node's control points. It reports `CG_NODE_NOT_FOUND` only when that
`ElementInterpolation_t` is itself `IsoParametric`, where nothing is stored anywhere and the
standard node layout applies — which reduces to C-06.

### C-08 — `SpatialOrder = 0` is valid, and does not constrain `TemporalOrder`

`DECIDED` (defect fix, no vote). The draft flagged `SpatialOrder = 0` as an error under
`cgnscheck -s` "because no valid Lagrange basis corresponds to it", and required
`TemporalOrder > 0` to imply `SpatialOrder >= 1`. Review objected on two grounds, both correct:
degree 0 is a perfectly valid modal basis, and a solution constant in space but varying in time
is exactly what an unsteady finite-volume scheme produces.

Neither restriction is defensible. v2's own text describes "standard interpolation (i.e.
constant per element)" as a case the standard covers, so degree 0 was always in scope. For a
modal basis it is the single constant monomial, $N_\mathrm{modal} = \binom{0+d}{d} = 1$; for a
Lagrange basis it is one control point whose nodal function is identically one, and a single
point is unisolvent for $P_0$ — so the "no valid Lagrange basis" claim was wrong too, not merely
too broad. The coupling constraint went with it: `SpatialOrder = 0` with `TemporalOrder = q`
gives $N_\mathrm{DOFs} = q+1$ per element by the general rule, with nothing special about it.

Strict mode now errors outside $[0,100]$ rather than $[1,100]$, and no constraint couples the
two orders. Needs matching changes in `cg_sol_interpolation_order_write` and `cgnscheck`.

### C-09 — The `IsoParametric` mesh write prohibition is withdrawn as vacuous

`DECIDED` (v4 draft; change-list item 22, motion clause 22). Found by an audit of the
write-path guards in the reference implementation on `CPEX45_high_order_wip` (2026-09-11).

v3's §Cross-Validation Rules (Writer) requires that `cg_element_isoparametric_write` "must not
be followed by `cg_element_interpolation_points_write` on the same node." The rule cannot be
stated in terms of anything a file records, and the draft now withdraws it.

**Why it is vacuous.** §`ElementInterpolation_t` fixes the interpolation type as the presence
or absence of the node's one optional array — absent ⇒ `IsoParametric` — and that encoding is
*total*. There is no third state for "a `ParametricLagrange` node whose points have not been
written yet," because such a node **is** an `IsoParametric` node. The two writers the rule
distinguishes produce the same node byte for byte; in the reference implementation
`cg_element_isoparametric_write` is a direct alias of `cg_element_interpolation_write` plus an
in-memory flag. So the forbidden sequence yields a file indistinguishable from one written the
approved way, and the rule's only content is which of two synonymous function names the caller
reached for.

**What replaces it.** The positive statement the rule was reaching for: adding the array to a
node that has none changes that node's type from `IsoParametric` to `ParametricLagrange`, and
is permitted in `CG_MODE_MODIFY` — which is what that mode is for.

**Why not make it enforceable instead.** That was considered and rejected. Giving
`ElementInterpolation_t` an explicit `InterpolationType` child — symmetric with
`SolutionInterpolation_t`, which has one — would make the rule hold for the life of the file,
but it would be storing the writer's *intent*, which is not a property of the mesh and which
no reader needs in order to interpret the node. That is the shape of attribute D-01 declined
to require, here in a stronger form: `ControlPointDistribution` at least describes the data,
whereas this would describe only what its author meant to do next. It would also contradict
§`ElementInterpolation_t`'s own "not stored explicitly as a child node" sentence and change the
wire format of a node adopted in v2 — a large price for re-enabling a check that excludes no
file.

The asymmetry with `SolutionInterpolation_t` is what makes the mesh-side rule look enforceable
when it is not, and it is worth stating plainly: on the solution side the type is explicit and
durable, on the mesh side it is inferred and therefore session-scoped. Only the solution side
could carry a rule of this kind.

**Test of whether a cross-validation rule belongs.** The modal-node rule immediately above the
withdrawn one excludes a file §Validation Requirements names as rejectable. This one excluded
no file. That is the distinction worth keeping in mind if a similar rule is proposed again.

**Implementation consequence.** The reference implementation's session-scoped guard in
`cg_element_interpolation_points_write`, and the in-memory `isoparametric` flag it tests
(reset to 0 on every read, since the file holds nothing to restore it from), become dead code
and should be removed on `CPEX45_high_order_wip`.

### C-10 — Degree limits split into normative representability and advisory plausibility

`DECIDED` (v4 draft; change-list item 23, motion clause 23). Found by an audit of the
degree-range checks in the reference implementation on `CPEX45_high_order_wip` (2026-09-11).
**Supersedes the final paragraph of C-08**, which set strict mode to error outside $[0,100]$.

v3's §Polynomial Degree and Geometric Order Limits says the writer "accepts any value ≥ 0",
and that `cgnscheck -s` reports a spatial degree outside $[0,100]$, or a temporal degree
outside $[0,10]$, as an **error**. Both halves are wrong, in opposite directions, and they are
jointly unimplementable by any library that bounds the degree anywhere.

**The writer half is too permissive.** A degree is writable only if it can be read back. The
reference implementation already rejects a stored degree outside $[0, `CG_MAX_ORDER`]$ (=1000)
*on read*, in `cgi_read_sol` and `cgi_read_solution_interpolation` — pre-existing, committed
code. Following the adopted text literally therefore makes the library emit files it cannot
itself reopen. Verified empirically: writing spatial degree 1500 through the raw `cgio` layer
produces a file whose `cg_open` fails with "out of valid range [0, 1000]". v4 makes
representability normative and requires the write-side and read-side bounds to agree.

Note the cap is a *necessary, not sufficient* condition: `HEXA_8` at spatial = temporal = 1000
is inside $[0,1000]$ and still overflows the `int` DOF count. The DOF-count overflow check is
the operative limit; the cap is a cheap pre-filter. The standard had no text on integer
overflow at all — confirmed, the word appears five times and every one is floating-point.

**The `cgnscheck` half is too strict.** $[0,100]$ and $[0,10]$ are engineering heuristics. A
degree above them is unusual, not non-conformant, and failing such a file inverts what a
conformance checker is for. v4 keeps both as warnings in all modes and forbids escalation.

**Implementation consequence.** `cg_sol_interpolation_degree_write` gains the upper bound
(it had only a negative check); `cgnscheck` gains a two-tier check — error outside
$[0, `CG_MAX_ORDER`]$, warning outside $[0,100]$/$[0,10]$, never escalating the latter. The
error tier is unreachable in practice and kept only as defense in depth: `cgnscheck` obtains
the degrees from `cg_sol_interpolation_degree_read`, so `cg_open` has already applied the same
bound — verified empirically, and the `cg_open` diagnostic already names the degree and the
range, so no diagnostic quality is lost.

### C-11 — D-03's order→degree rename is complete in the implementation

`DECIDED` (no spec change; closes the dangling follow-up in D-03). 2026-09-11.

D-03 adopted the rename on 2026-08-04 and recorded that the implementation still used the old
names, "see the open follow-up item." No such item was ever written — the reference was the
only trace of it anywhere in this file's history — so the rename was applied to the on-disk
node names and the public function names and then stopped there. This entry closes it.

**What was already done** (verified, not assumed): every on-disk name and every public
function name. The spec side is clean too — every residual `SpatialOrder`/`TemporalOrder` in
the `.tex` is either inside a `v2quote` (correctly preserved verbatim) or is text *describing*
the rename. `cgns_internals.c` and `cgns_f.F90` had no stale names.

**What was left, and is now done:** user-facing strings and doxygen still said "order", and
several named `SpatialOrder`/`TemporalOrder` as if they were current on-disk nodes — including
a `cgnscheck` error message and two `cgi_error()` strings. ~70 lines across `cgnslib.c`,
`cgnslib.h`, `cgns_internals.c`, `cgnscheck.c` and `test_error_handling.c`. Two deliberate
exclusions, both verified against the spec:

- **Geometric element order stays "order."** §Polynomial Degree and Geometric Order Limits
  calls it "the unrenamed, pre-existing element-type concept, not `SpatialDegree`," so
  `cg_npe_ho`'s `order` argument and `CG_MAX_ORDER` keep their names. (`cg_npe` is also
  already released, so its signature is fixed regardless.)
- **One verbatim v2 quotation kept**, in `cgnslib.h`'s §3.2.5-vs-§5.3 storage note, on the
  same principle the spec's own `v2quote` blocks follow.

**On D-03's `sd`/`td`.** D-03 records the renamed scalar arguments as `sd`/`td`. That spelling
never reached the spec — it has **zero** occurrences of either, showing only positional call
examples — and the implementation uses `spatialDegree`/`temporalDegree`, which is more
descriptive and contradicts no normative text. Keeping the implementation's spelling. Noting
it here so the difference is not rediscovered later and mistaken for a divergence.

Separately, the family-level functions take `os`/`ot`, and **the spec uses those same names**
(§API tables: "`os` Spatial interpolation degree"), so spec and implementation already agree.

### C-12 — No parallel `CharacteristicLength` read counterpart in v4

`DECIDED` (v4 draft; documentation only — no new change-list item or motion clause, since it
explains the scope of the existing item that adds the parallel writer). 2026-09-11.

An implementation review flagged the missing `cgp_sol_characteristic_length_read_data` as an
API asymmetry. It is deliberate, and §`CharacteristicLength` in parallel now says so, because
it reads as an oversight and will otherwise be re-raised every review.

A partitioned **write** through the whole-array call is *impossible* — no rank holds the whole
array — which is what earns `cgp_sol_characteristic_length_write_data` its place in an
amendment that otherwise adds no API. A partitioned **read** is under no such constraint:
`cg_sol_characteristic_length_read` returns the whole array on every rank and each takes its
own elements' factors. More data movement than a hyperslab read, but the array is `PhysDim`
factors per cell against $N_\mathrm{DOFs}$ per cell for the field arrays it accompanies — the
smaller object, by the interpolation degree's growth, in every case the type is used for.

So a hyperslab reader is a *performance* addition, not an *enabling* one, and v4's stated rule
for touching the API is "a capability the standard already grants cannot otherwise be exercised
at all." Deferred to a later proposal where it can be argued on measurements.

### C-13 — 2026-12-02 implementation review

`DECIDED` (v4 draft; editorial and implementation-recording, no new change-list item).
2026-12-02. An implementation review of `CPEX45_high_order_wip` found places where the spec
was silent or contradicted itself, and the implementation had to choose. The choices are now
written into the spec where each belongs.

- **`UserDefined`/`Null` `InterpolationType` leaves `N_DOFs` undefined.** §ndofs defines the
  count for the four named types only. A reader reports such a node as a named cause and
  continues with field-length validation disabled; a field write that needs its count is
  rejected. Same treatment as an unresolved triplet (§"When no `SolutionInterpolation_t`
  resolves").
- **Writer obligation for a missing `SolutionInterpolation_t`.** Item 8 put the obligation on
  the finished file; §ndofs said "a write that cannot resolve one must be rejected". Both now
  say what the library does: the family nodes and `InterpolationDegrees` may be written in any
  order, but the *field* write (`cg_field_write`, `cgp_field_write` and their partial and
  general variants) is rejected, naming the cause, when a covered element's basis cannot be
  resolved, since it cannot size the array otherwise. `cgnscheck -s` covers a file finished
  without a field array.
- **`IsoParametric` points read with a disagreeing stored degree.** §Resolving `IsoParametric`
  (b) has a reader ignore the stored `SpatialDegree` and warn; the library does exactly that,
  in both directions. (A first cut refused a mesh node with *more* points than the stored
  degree implies, to protect callers sizing buffers from the degree; dropped, since no such
  caller exists and the spec's rule is unconditional.)
  `cg_solution_interpolation_npoints_read` now resolves `IsoParametric` and returns the mesh
  node's count; it is the documented sizing call. Informative note added at the points-read
  paragraph. The Error-Code Semantics table now gives the full outcome: `CG_OK` when exactly
  one `ElementInterpolation_t` shares the basic tag and stores points, `CG_NODE_NOT_FOUND`
  when none does or that one is itself `IsoParametric`, `CG_ERROR` when several do. Item 24's
  "`CG_ERROR` … otherwise" was narrowed to the several-share case to match.
- **`TemporalDegree ≠ 0` on an `IsoParametric` node.** Writer rejects; reader warns. It is
  not on the reader-reject list, and is not added to it.
- **`CartesianMonomialsPascal` on `CellDimension ≠ PhysDim`.** Writer rejects; the library
  reader warns; `cgnscheck` errors under `-s` and warns otherwise.
- **`CharacteristicLength` "absent otherwise".** The library writers refuse the array unless
  the solution has `InterpolationDegrees` and the zone family has a
  `CartesianMonomialsPascal` `SolutionInterpolation_t` at those degrees, so both must be
  written first. `cgnscheck` reports a present array otherwise (error under `-s`).
- **`MonomialCoefficients` on read.** Item 11 said a pre-release file carrying one "is read by
  ignoring it", while §Reader validation required rejecting it. Resolved in favour of
  rejection: nothing was released, so there are no such files to accommodate, and one rule
  for every unrecognised array name is simpler. Item 11's sentence is removed. (A first cut
  went the other way and added a carve-out; withdrawn.)
  §Cross-Validation Rules (Writer) no longer tells a modal writer to write coefficients
  instead.

**Corrections to counts and figures, same pass.** The package has twenty-five items, not
twenty-four; the intro's grouping is 1–6, 7–20, 21–25, and its API references are now items 4,
11, 18 and 22. The motion had no clause adopting item 17 (`DataDimension()`/`DataSize()`); one
is added as clause (15), so the later clauses move up by one — C-09's "motion clause 22" is
now clause 23 and C-10's "motion clause 23" is now clause 24. The Warp & Blend displacements
are restated in the bi-unit frame in which the 10⁻⁸ tolerance is defined (Hesthaven–Warburton
construction, largest node displacement between the tabulated α and α = 0): `TRI` 7.22×10⁻⁵ /
7.69×10⁻⁴ / 3.05×10⁻² at p = 4 / 5 / 10, `TETRA` 7.92×10⁻⁵ / 1.43×10⁻² / 1.82×10⁻². The
earlier 6×10⁻⁵ at p = 4 was the equilateral-frame figure (5.6×10⁻⁵ for both). α is inert at
p ≤ 3 for `TRI` as well as `TETRA` — at p = 3 the single interior node is the centroid, where
the warp vanishes (computed displacement 1.4×10⁻¹⁷ with α = 1.4152). The conclusion stands:
the ambiguity reaches geometric degree 4, `TRI_15` and `TETRA_35`.

---

### C-14 — The Cartesian modal origin may be recorded (`ExpansionOrigin`) — v4 item 34

**Decision.** An optional `R8` array `ExpansionOrigin`, shape `[PhysDim, |E|]`, in
`InterpolationMetadata`. Present: it is the origin and a reader must use it. Absent: the
vertex mean of the principal vertices applies, so existing files keep their meaning. No
dedicated API: written and read with the existing `cg_array_*` / `cgp_array_*` calls.

**Basis.** The Taylor-basis DG method the type is built for (Luo, Baum & Löhner 2008) and
k-exact finite-volume reconstruction expand about the cell centroid. The centroid equals the
vertex mean only on straight-sided simplices and parallelograms (bi-unit pyramid: vertex mean
w = −0.6, centroid w = −0.5). At degree 1 the constant coefficient is the cell mean only with
the centroid as origin. The standard already applies "recorded, not recomputed" to the scale
factors; this applies it to the origin.

### C-15 — The time slab of a space-time solution is recorded (`TimeSlab`) — v4 item 35

**Decision.** An `R8` array `TimeSlab`, length 2, `[T_n, T_{n+1}]` with `T_n < T_{n+1}`, in
`InterpolationMetadata`; required when `TemporalDegree > 0`, absent otherwise. Where the
solution is named in `FlowSolutionPointers`, that step's `TimeValues` entry must lie within
the slab. Two accessors.

**Basis.** SIDS §11: `BaseIterativeData_t` holds one `TimeValues` entry per step and
`FlowSolutionPointers` ties one solution to one step; nothing associates a solution with an
interval, the SIDS does not say whether a step's time starts or ends one, and a file need
not carry `BaseIterativeData_t`. Without the slab the temporal degrees of freedom cannot be
placed in physical time. No released library can write `TemporalDegree > 0`.

**Consequence of C-14 and C-15.** The container admits exactly the three `DataArray_t`
children the standard names, and is present when at least one of them is.

### C-16 — The incomplete simplex, prism and pyramid types get no space — v4 item 33

**Decision.** Confirmed as drafted. `TRI_9`, `TRI_12`, `TETRA_16/22/34`,
`PENTA_24/33/38/66` and `PYRA_21/29/P4_29/50` remain mesh element types; no
`ElementInterpolation_t` and no `IsoParametric` resolution is defined for them.

**Basis.** SIDS §3.3 defines these types by node count and position only. Gmsh
(`pointsGenerators.cpp`, `gmshGenerateMonomialsTriangle(order, serendip=true)`) uses for the
9-node triangle the cubics without `uv`, a space that does not contain the quadratics; the
textbook (Zienkiewicz) 9-node triangle is a different space that does. Two conventions in
use disagree on the same nodes, so no definition here would match existing data.

### Sources and what is still unverified

Read: local SIDS at `/Users/brtnfld/packages/cgns.github.io` and
[cgns.org/standard.html](https://cgns.org/standard.html) (§3 Conventions, §7.7
`FlowSolution_t`, §11 Time-dependent flow);
[Gmsh `pointsGenerators.cpp`](https://raw.githubusercontent.com/live-clones/gmsh/master/src/numeric/pointsGenerators.cpp).

**Papers checked against full text on 2026-12-06:**
- Luo, Baum & Löhner, JCP 227 (2008) 8875–8893. Confirmed: the expansion is about the cell
  centroid (§2, eqs. 10–11), and eq. 16 normalises by `Δx = 0.5 (x_max − x_min)`, the half
  extent, "to improve the conditioning of the system matrix".
- Kuzmin, arXiv 2004.03521v1. Confirmed: a P1 Taylor basis about the centroid with a
  per-direction factor (eq. 5). The factor is the **full** extent
  `max |e_k·(x − y)|`, not the half extent; the spec now attributes the two separately.
  The bibliography cites the arXiv preprint, which is the version read.

**Bedrosian (1992), checked on 2026-12-06 through a published transcription, not the paper:**
- libMesh's `PYRAMID13` shape functions (`src/fe/fe_lagrange_shape_3D.C`), which cite
  Bedrosian, IJNME 35, pp. 95–108, span exactly the spec's 13-dimensional `PYRA` space
  (each set lies in the span of the other to 1e-15 at 4000 points), and contain P2.
- VTK's `vtkQuadraticPyramid` functions, polynomial in collapsed coordinates, span a
  different space that does not contain P2. The spec follows Bedrosian and says so.
- The paper itself has still not been read; the page range in the bibliography (95–108)
  is taken from libMesh's citation.

**Complete pyramid space (BCD10), checked on 2026-12-07 through the authors' own restatement:**
- Bergot & Duruflé, "Approximation of H(div) with high-order optimal finite elements for
  pyramids, prisms and hexahedra" (author's copy, math.u-bordeaux.fr/~durufle), citing
  BCD10 for the continuous space: `B_r = P_r(x,y,z) ⊕ Σ_{k=0}^{r−1} P_k(x,y) (xy/(1−z))^r−k`,
  on the cube `[−1,1]² × [0,1]` `span{x̃^i ỹ^j (1−z̃)^k : 0 ≤ i,j ≤ k ≤ r}` with
  `x̂ = x̃(1−z̃)`, `ŷ = ỹ(1−z̃)`. The spec's `sec:pyramid-space` states exactly this, and
  the reference evaluator (`src/tests/ho_basis_eval.h`) builds it and finds it
  unisolvent on the equispaced pyramid lattice for p = 1..4 (5/14/30/55 points).
- BCD10 itself has not been read.

## Naming note

Entries below use `LagrangeControlPointDistribution_t`, the name in force when
those decisions were taken — B-1 records the ballot item as voted. **v4 renames
it to `ControlPointDistribution_t`**, the v3 name being 34 characters against
CGNS's 32-character limit and therefore unstorable. The historical names are
left as written on purpose: this file is an audit trail, and rewriting it to the
current spelling would misrepresent what was decided and under what name.

---

## Version 4 scope (recorded here, not in the spec)

v3.0 was adopted 2026-08-04 and tagged `v3.4`. Version 4 is a **corrections**
amendment: it adds no capability, no node type and no enumerator. It touches the
API in a bounded way — four entries added (three in item 18, one in item 22), two
removed (item 11), and four existing signatures changed (three in item 4, one in
item 22), each argued at its point of use. The twenty-five items are in the
amendment package at the front of `CPEX-0045-high-order-interpolation.tex`.
(Counts corrected 2026-12-02; see C-13. The per-item notes below keep the
numbering in force when they were written; in the current package their item 15
is item 20, and their items 20–24 are items 21–25.)

Items 1–6 came out of implementing v3. **Items 7–19 came out of a later audit
(2026-08-06)** against `origin/CPEX45_high_order_wip` and the released
`origin/develop`, and are of one kind: rules the adopted text *uses* without ever
stating. Three of the four were guessed at by the reference implementation, and
guessed wrong — which is the argument for writing them down rather than leaving
them to be inferred a second time by someone else.

- **Item 7 — `N_DOFs(e)` defined per interpolation type.** Every sizing rule in
  the standard is written in terms of a quantity v3 never defines; it says only
  that the count comes "from the matching `SolutionInterpolation_t`", which is a
  pointer, not a formula.
- **Item 8 — a missing `SolutionInterpolation_t` is a rejection.** v3 calls a
  failed lookup "a normal result"; for an element inside a high-order block it
  leaves `L` uncomputable.
- **Item 9 — `IsoParametric` resolves by exact element tag.** The basic-tag
  normalisation adopted in v3 (change-list item 7 of that package) discards
  exactly the distinction `IsoParametric` needs when a family holds both
  `TETRA_10` and `TETRA_35`.
- **Item 10 — sequencing and scope.** `GridLocation_t = 9` collides with
  CPEX-0047's `IntegrationPoint`; traversal order anchored to `ElementRange`;
  `Structured` and `Rind_t` excluded.
- **Item 11 — `MonomialCoefficients` withdrawn**, with
  `cg_solution_interpolation_coefficients_{read,write}`. See below.
- **Item 12 — `InterpolationType_t` defined as an enumeration.** v3 gave four
  values in prose: no `Null`, no `UserDefined`, no count constant, no name table,
  no accessor. v3 closed this same gap for the distribution enum (M1/M2 in the
  review log) and left the original open.
- **Item 13 — File Mapping rows for both enumeration nodes completed.** They gave
  the label where the datatype belongs and omitted rank and dimension values.
- **Item 14 — front-matter orientation.** Which method families the standard
  serves; the practical consequence of hanging everything off `Family_t`; the
  four uncited bibliography entries.
- **Item 15 — three small corrections.** `Equidistant` on simplices (the 1D
  formula does not describe simplex nodes); Fekete recorded as `UserDefined`;
  the modal compliance test, whose expected coefficients held only for `h = 1`.

**Items 20–24 came out of a final pre-vote audit (2026-08-07)** that read the
adopted text against `CPEX45_high_order_wip` line by line rather than reasoning
about either alone. They are of a third kind: in each the standard and the code
say different things, and in four of the five it is the *code* that has to
change.

- **Item 20 — `CartesianMonomialsPascal` requires `CellDimension = PhysDim`.**
  The modal cardinality counts monomials in the *element* dimension while the
  basis is built in the physical frame and `CharacteristicLength` carries
  `PhysDim` factors. On a surface mesh (`CellDim` 2, `PhysDim` 3) the type is
  ill-posed, not merely ambiguous: three global coordinates restricted to a
  2-manifold are linearly dependent, so no subset of `C(p+2,2)` monomials spans
  a determined space.
- **Item 21 — an absent `LagrangeControlPoints` is given a meaning, and a
  present one's length is made reachable.** v3 gives the array cardinality `0:1`
  while defining `N_DOFs` as the array's own slow axis, which absence leaves with
  nothing to read; v4 states the rule the implementation supplies — absent means
  the complete space of the declared degree on the standard lattice. (A first
  draft of this item *required* the array; four existing tests write bare
  `ParametricLagrange` nodes, which is what showed the absent case to be a real
  and useful one rather than an oversight. Recorded because the wrong reading was
  plausible.) And because a
  solution node is keyed by (basic type, p, q), that key does not distinguish the
  complete space from the edge-serendipity space of Table 2 — the stored count
  is the only record of the difference. **The API could express neither**: the
  writer derived the length from (type, p, q) so it could only ever write a
  complete space, and the reader *rejected* any node whose count differed.
  Serendipity solution spaces, which the standard inherits from approved v2 and
  which item 14's upper-bound check exists to protect, could be neither written
  nor read. v4 adds an `npts` argument to the writer and a
  `cg_solution_interpolation_npoints_read` accessor. This is the one item where
  the corrections/capability line was hard to draw; it falls on the corrections
  side because the capability is already adopted and what is missing is the means
  to exercise it.

  **Settled: the API change is not a compatibility question.** Re-verified
  2026-08-07 — the entire CPEX-0045 API surface (the family-level interpolation
  calls, the `FlowSolution_t` accessors, the `GridLocation_t` enumerator and both
  new enumerations) appears **zero** times on `origin/master`, on
  `origin/develop` and in `release/v4.5.2`. Changing a signature that has never
  shipped costs nothing outside the reference branch, so items 4, 11, 17 and 21
  are to be judged on what the API *should* be, not on what it would break. This
  is the same footing the register has recorded since the v3 deliberations.
- **Item 22 — the extent rule for `ElementInterpolation_t`.** Item 14's three
  conditions are written in `p` and `q`, and a mesh node carries neither. The
  mesh case is the stricter one: fast axis = element dimension, slow axis =
  `cg_npe` of the exact tag, as an equality.
- **Item 23 — a family-level `IsoParametric` points read must report ambiguity.**
  Item 9 resolves per element by exact tag; this call has no element and the
  stored tag is the basic one, so where a family holds both `TETRA_10` and
  `TETRA_35` it cannot say which basis is meant. The implementation returned
  whichever node it met first — a child order the SIDS does not constrain.
- **Item 24 — two corrections to §Fortran Bindings.** The optional-argument rule
  it states was not implemented (all four coordinate arguments were mandatory
  assumed-size arrays), and the justification given for it was wrong: a dummy
  array is never read, so the argument is about expressiveness, not memory
  safety.

Plus three new sections: **Parallel I/O**, **Worked example**, **Compatibility**,
and a Fortran argument-mapping table.

**Implementation divergences fixed in the same pass**, where the adopted text was
already correct and the code was not — recorded here because they are the
evidence behind "the reference implementation implements this package":

- **Both enumeration nodes were stored as `I4`**, not as the enumerator's name in
  `C1` that the File Mapping specifies and that every other CGNS enumeration node
  uses (`GridLocation_t`, `DataClass_t`, …). This is the one divergence that
  reached the wire format. It also mattered beyond convention: the document's own
  argument for why the `GridLocation_t = 9` collision with CPEX-0047 is harmless
  is that the token is stored as a string, and that argument did not hold for
  these two.
- **`Rind_t` under `InterpolationPoints`** was added to the expected field length
  by both the read and write paths, giving the node the meaning the standard
  denies it — and disagreeing with `cgnscheck`, which reports its presence. It is
  now ignored, and its presence disables field-length validation rather than
  failing the open, on the same reasoning as an unresolvable basis.
- **The cell-dimension filter was per section, not per element**, so faces inside
  a `MIXED` section counted as solution DOFs.
- **`cgi_check_location` accepted `InterpolationPoints` on a `Structured` zone**,
  which the adopted text forbids.
- **`cgnscheck` compared the complete-space count** against a buffer only
  `npts_stored` of which had been filled, and left `dist_ierr` uninitialised on
  the `IsoParametric` branch of the element path.

**On the reference implementation.** Items 7–9 were derived from the specification
text, not from a defect report. `CPEX45_high_order_wip` had already arrived at the
same rules independently — the sizing path branches on `InterpolationType`, reads
the Lagrange count from the stored array, filters sections on element dimension,
and accepts degree 0. That agreement is worth recording twice over: it is evidence
the rules are right, and evidence that they were being supplied by the implementer
rather than by the standard. A second implementation has nothing to agree with
until the text states them.

**Correction to item 5's risk statement.** It put the range where the Warp\&Blend
α is inert at "degrees ≤ 3 … which covers every geometric order `ElementType_t`
can express". Both halves were wrong: α is inert at p ≤ 3 for both `TRI` and
`TETRA` (for `TRI` at p = 3 the one interior node is the centroid, where the warp
vanishes, so the tabulated 1.4152 has no effect), and `ElementType_t` reaches
geometric degree 4 (`TRI_15`, `TETRA_35`), where α is 0.1001/0.1002 and the
largest node displacement against α = 0 is 7.2×10⁻⁵ (`TRI`) and 7.9×10⁻⁵
(`TETRA`) in the bi-unit reference frame in which the tolerance is defined —
nearly four orders above the 10⁻⁸ tolerance the item fixes. The ambiguity does
reach mesh control points. Corrected in the package. (This paragraph first gave
"p ≤ 2 for `TRI`" and "6×10⁻⁵ — four orders", mixing an equilateral-frame
figure into a bi-unit tolerance; corrected 2026-12-02, see C-13.)

**Item 6 changes the on-disk layout** — one of two that do, item 11's withdrawal
of `MonomialCoefficients` being the other (corrected 2026-12-02). It relocates
`CharacteristicLength` out of the `FlowSolution_t` field list into a normative
`InterpolationMetadata` container. It is filed as a correction rather than a
capability because it removes a node from where v3 put it and adds nothing, and
it is labelled a wire-format change so that it reads as one.

Why it was raised after v3 was adopted, for the record. The v3 clarification
(change-list item 6) states the collision with the `FlowSolution_t` field
convention and adopts an exclusion-by-name rule to resolve it. The committee was
asked *how to handle the collision* and answered; it was never asked *whether
there should be one*. Checking against the library showed the rule cannot be
honoured where implementations read:

- `cgi_read_sol` enumerates fields by node **label** —
  `cgi_get_nodes(id, "DataArray_t", &nfields, ...)` — then requires every entry to
  match the shape from `GridLocation`, returning `CG_ERROR` otherwise. A
  name-based exception has nowhere to attach.
- `cg_nfields` has meant "count of `DataArray_t` children" for the life of the
  library. The v3 layout redefines it as "…minus a name table", for all callers.
- The reference branch had to add `cgi_is_sol_metadata_array()` — a `strcmp`
  against the literal string — plus a `cgio_get_name` pass over every
  `DataArray_t` child of every `FlowSolution_t` in every file. Its own comment
  records that without it the size check "rejects the file outright".
- The predicate is written as an extensible name list, so the next extension
  wanting per-element metadata adds an entry. Independent readers never get any
  of it.

`UserDefinedData_t` is already a permitted child of `FlowSolution_t` in v3's own
node definition, and released `cgi_read_sol` already traverses it
(`cgns_internals.c:1833`), so the relocation needs no library addition — the name
predicate and filter pass are deleted, not rewritten, and
`cg_sol_characteristic_length_{read,write}` keep their signatures.

Weighed and rejected: a dedicated typed node. Cleaner, but a genuine addition,
which would push this to a new CPEX and past the point where nothing has been
released.

Two things deliberately stay out, and are recorded here rather than in the
published document — naming a deferred capability inside the amendment package
only puts it back on the agenda, and the deferral is already on record:

- **The control-point lattice helper.** D-04's outcome stands unchanged:
  deferred to a future CPEX, tracked in
  [CGNS/CGNS#976](https://github.com/CGNS/CGNS/issues/976). CPEX-0045 v4 is
  still CPEX-0045, so adopting it there would reverse that decision rather than
  carry it out.
- **A way to name L2-orthogonal modal bases.** These sit behind the explicit
  symbolic representation of interpolation functions that v2 anticipated and v3
  deferred. That is a new mechanism, not a correction.

---

## D. Closed

### D-01 — Is `LagrangeControlPointDistribution` required or recommended?

- **Status:** `DECIDED`
- **Raised by:** reviewer comment on the change-list entry (Overleaf); raised a second time,
  independently, against the `ElementInterpolation_t` node definition
- **Spec refs:** §Lagrange Control Point Distribution; change-list item 1; File Mapping (both
  node tables); Validation Requirements (Reader); Cross-Validation Rules (Writer);
  Compliance Tests
- **Current draft:** recommended, not required; coordinates authoritative on conflict

**Background.** The original rationale claimed a reader "cannot reconstruct basis functions
from control-point positions alone." That is false as the format stands.
`LagrangeControlPoints` stores the parametric coordinates explicitly, and the element type
and order fix the reference domain and the polynomial space, so the nodal basis is uniquely
determined by $\lambda_i(\mathbf{u}_j)=\delta_{ij}$ wherever the stored point set is
unisolvent. The attribute is derivable from the data, not needed to interpret it.

The same reviewer raised this a second time against the `ElementInterpolation_t` node
definition, and added the sharper form of the objection: the two children are *redundant at
best and inconsistent in general*. That exposed a real gap — the draft had no rule for what a
reader should do when the stored coordinates and the named distribution disagree. It now has
one (see "Resolved sub-question" below), but the committee should still settle the
required-versus-recommended question itself.

**Resolved sub-question (editorial, no vote needed).** Precedence on conflict. The draft now
states that the coordinates are authoritative and the name is advisory: a reader must build a
basis interpolating at the stored coordinates, may use the named family only after confirming
agreement within tolerance, must fall back to the coordinates and warn otherwise, and must
never silently substitute the family's nodes. A mismatch is explicitly *not* grounds for
rejecting the file. Writers must not record a disagreeing name, and `cgnscheck` reports a
mismatch (error under `-s`, warning otherwise) with the remedy being to fix or drop the name,
never to alter the coordinates. This mirrors the existing `CharacteristicLength` rule, where
writers record the factors they actually used and readers must not recompute a formula.

**Question.** Which of these does the committee want?

1. **Recommended (current draft).** Justified by conditioning (closed-form barycentric
   weights beat inverting an ill-conditioned Vandermonde matrix at high $p$), precision
   (stored coordinates are `R8`-rounded, whereas the interior nodes of the non-equidistant
   families are irrational at all but the lowest orders), and validation (`cgnscheck` can
   cross-check the stored points against the named family).
2. **Required.** Keeps the stronger conformance statement, but the spec would be mandating
   an attribute that carries no information a conforming reader needs.
3. **Make it load-bearing.** Allow `LagrangeControlPoints` to be *omitted* when the
   distribution is named, implying the points from family + order + element type. This is
   the only option under which the original rationale is correct as written.

**Design notes.** Option 3 is the only option that eliminates the redundancy rather than
managing it — under options 1 and 2 the two children coexist and the precedence rule is what
keeps them consistent. Its storage saving, sometimes cited in its favour, is in fact small:
`ElementInterpolation_t` hangs off `Family_t`, so the coordinate array is already shared across
all elements of a type and order rather than stored per element. So option 3 should be judged on
removing the redundancy, not on file size.

**Draft position (placeholder, not a preference).** The draft implements option 1, with an
explicit precedence rule so the "inconsistent in general" case is defined rather than left to
implementations. This is only so the document is internally consistent while the question is
open. Option 3 remains fully available: it is the only option under which the two children
cannot contradict each other, because only one of them would be present.

**Reviewer response (2026-07-30, Tobias Leicht).** Supports option 1 — what the draft does. No
argument advanced for option 2 or 3.

**Outcome (2026-08-04 Steering Committee meeting).** Adopted option 1, recommended —
not required. `LagrangeControlPointDistribution` stays optional, with the precedence
rule (coordinates authoritative on conflict) as drafted. Reflected in
`CPEX-0045-high-order-interpolation.tex` (unchanged from the draft position) and in the
motion adopted the same day.

---

### D-02 — Keep the `InterpolationPoints` enumerator name, or rename?

- **Status:** `DECIDED`
- **Raised by:** reviewer comment on the change-list entry (Overleaf)
- **Spec refs:** §New `GridLocation_t` Value: `InterpolationPoints`; change-list item 2;
  ~20 further mentions
- **Current draft:** name kept; explanatory gloss added

**Background.** "Interpolation points" describes the Lagrange case accurately but not the
modal types, where the stored entries are expansion coefficients with no associated point.
The reviewer confirmed the *content* is correct — the sizing rule and element-index
semantics are stated once and hold for both flavours — and scoped the objection to naming.

**Question.** Keep `InterpolationPoints`, or rename to something flavour-neutral such as
`InterpolationDOF`?

**Scope, verified against the draft.** Nothing here constrains the choice:

- The enumerator appears only as an argument *value* (`loc` in `cg_sol_ptset_write`), never
  in a function name. A rename changes no API signature.
- `cg_solution_interpolation_points_write` and siblings are named for the
  `LagrangeControlPoints` array, not for this enumerator, and are already rejected for
  modal types. They are unaffected.
- No released CGNS version writes value 9, so there is no archival-file compatibility to
  protect.

**Arguments for keeping the current name.** Every other `GridLocation_t` value names a place —
`Vertex`, `CellCenter`, `FaceCenter`, `EdgeCenter` — so `InterpolationDOF` would sit oddly in
that list. And no name repairs the underlying awkwardness: applying `GridLocation` to modal
coefficients is an abuse whatever it is called, since coefficients are not located anywhere.
A better name is less wrong, not right.

**Timing.** Once the enumerator is approved and the value ships, the name is effectively
permanent, so this is best settled now rather than deferred — a point about reversibility, not
about effort.

**Reviewer response (2026-07-30, Tobias Leicht).** Supports keeping `InterpolationPoints`,
while maintaining that the name is not "correct". Reasoning: the underlying problem is probably
not resolvable, because `GridLocation` must be specified but in the modal case there is no
location; and `InterpolationDOF` is not clearly better for intuitive understandability. Given
that, keeping `InterpolationPoints` is the most consistent choice — it matches the concept of
`GridLocation` — provided the generalised meaning in the monomial case is documented briefly
but clearly.

This converges with the draft, and independently reaches the same conclusion the register
records above: no name repairs the abuse, so a better name would be less wrong rather than
right. The reviewer asked for the gloss to be brief as well as clear; §New `GridLocation_t`
Value currently spends a full paragraph on it, which may be worth tightening.

**Outcome (2026-08-04 Steering Committee meeting).** Adopted option 1, keep
`InterpolationPoints` — glossed as labelling the per-element block of degrees of
freedom. No rename. Reflected in `CPEX-0045-high-order-interpolation.tex` (unchanged
from the draft position).

---

### D-03 — Is "order" the right word for what is actually a polynomial degree?

- **Status:** `DECIDED`
- **Raised by:** reviewer comment on the modal cardinality passage (Overleaf)
- **Spec refs:** §Conventions ("Order denotes polynomial degree"); §Parametric Modal
  Interpolation; `InterpolationOrders`, `SpatialOrder`, `TemporalOrder` throughout
- **Current draft:** names kept; explicit terminology note added in §Conventions

**Background.** The spec uses *order* to mean polynomial *degree*, whereas the common
convention is order $=$ degree $+1$. So `SpatialOrder = 2` here is quadratic, not the linear
approximation a reader expecting the other convention would infer. The reviewer noted this is
not a v3 slip but inherited from v2 — and the draft bears that out in v2's own words:

- v2's principles text describes the modal choices as "the maximum **degree** of a Pascal
  polynomial space", while the recorded field is named `Order`.
- A v2 quote defines the purely spatial case as "the (default) temporal order $q=0$" —
  constant in time, which under order semantics would be order 1.

So the usage is consistent and traceable, just mis-named.

**Question.** Which does the committee want?

1. **Keep the v2 names, document the meaning (current draft).** `InterpolationOrders`,
   `SpatialOrder` and `TemporalOrder` are established on-disk node and API argument names;
   renaming them breaks v2 compatibility for no change in information content.
2. **Rename to degree** (`SpatialDegree`, `TemporalDegree`, …). Terminologically correct, but
   changes on-disk names and API signatures, and diverges from approved v2 text.
3. **Keep the names but change the prose convention**, always saying "degree" in narrative
   text and treating "order" purely as a field name. This is close to option 1 and is what
   the draft now does for the numeric cases.

**Scope, verified 2026-07-29.** Option 2 would reach the `cg_sol_interpolation_order_{read,write}`
signatures with their `os`/`ot` arguments, and the on-disk `InterpolationOrders` node name.
**None of these are released:** `cg_sol_interpolation_order` and `InterpolationOrders` appear zero
times on both `origin/master` and `origin/develop`, existing only on `CPEX45_high_order_wip`. So
there is no compatibility constraint here either.

The one consideration that is not about effort: "order" is the term used in the v2 text the
Committee has already approved, so renaming means the v3 amendment departs from approved wording.
`InterpolationPoints` in D-02 has no such v2 precedent, being itself a v3 addition.

**Draft position (placeholder, not a preference).** The draft implements option 1: a normative
note in §Conventions stating that order means degree, that $p=1$ is linear and $q=0$ is
constant in time, and that this differs from the order $=$ degree $+1$ convention. The
confusing "order-2 modal interpolation" example has been reworded to "degree $p=2$
(quadratic)". Surfaced to the committee regardless, because if anyone *does* want the rename it
has to happen alongside the other v3 wire-format changes rather than later.

**Reviewer response (2026-07-30, Tobias Leicht).** Supports option 1 — keep the names, document
the meaning. Note that this reviewer is the one who raised the issue, so the objection is
satisfied by documentation rather than by a rename.

**Outcome (2026-08-04 Steering Committee meeting).** Adopted option 2, rename — the
opposite of the draft placeholder. `SpatialOrder`/`TemporalOrder` are
`SpatialDegree`/`TemporalDegree`; `InterpolationOrders` is `InterpolationDegrees`;
`cg_sol_interpolation_order_{read,write}` are
`cg_sol_interpolation_degree_{read,write}` with scalar arguments `sd`/`td`. Applied
throughout `CPEX-0045-high-order-interpolation.tex` (§Conventions rewritten; a new
`[NEW]` change-list item added recording the rename and its rationale) — **not yet
applied to the `CPEX45_high_order_wip` implementation**, which still uses the old
names; see the open follow-up item.

**Follow-up closed (2026-09-11).** The follow-up item this sentence points at was never
actually written — this dangling reference was its only trace in the file's history, which
is why the rename stalled half-applied. It is now closed by **C-11**; the implementation
carries the rename in full.

---

### D-04 — Specify a helper returning the standard control-point lattice, or defer it?

- **Status:** `DECIDED` — deferred
- **Raised by:** reviewer comment on the IsoParametric point reads (Overleaf), made twice
- **Spec refs:** §IsoParametric mesh interpolation; §Standard Coordinate Systems; §Mid-Level
  Library API
- **Current draft:** no such helper; the spec notes it as a candidate and leaves the choice open

**This is not a design question.** The design was settled during review and is recorded in
**C-06** and **C-07**: point reads report what the file contains, the solution-side call resolves
its reference to the mesh node, and the mesh-side call returns `CG_NODE_NOT_FOUND` because
nothing is stored anywhere. What remains is a scope call the committee is better placed to make.

**The question.** For an `IsoParametric` mesh node the control-point locations are normatively
defined — the equidistant lattice on the element's reference domain in standard node order — but
the library cannot return them, and neither can anything else in the API. Verified 2026-07-31:
`cg_npe_ho`, `cg_element_dimension`, `cg_element_basic_element_type` and
`cg_element_lagrange_interpolation_size` are all file-independent element-type queries, and none
returns locations. So every reader implementing the full interpolation machinery tabulates the
standard node ordering itself, independently, from the figures.

1. **Specify the helper in this amendment.** Adds one function returning the lattice for a given
   `ElementType_t`. Removes duplicated work from every reader. Cost is real and worth stating
   plainly: the library holds neither the coordinates nor the high-order node ordering in any
   form, so it means encoding the ordering for seven element families up to degree four, checked
   against the normative figures. A wrong table shipped as authoritative would be worse than no
   table.
2. **Defer to a future CPEX**, leaving the spec's note that it is a candidate. Keeps this
   amendment's scope as-is; the duplicated-effort problem persists.

**Reviewer position (2026-07-31, Tobias Leicht).** Raised the underlying point twice, on the mesh
and solution sides, which is why it is on the agenda rather than closed. Has not stated a
preference between specifying and deferring.

**Outcome (2026-08-04 Steering Committee meeting).** Deferred to a future CPEX (option
2). No helper specified in this amendment. The spec's existing note that this is a
candidate addition stands unchanged. Tracked in
[CGNS/CGNS#976](https://github.com/CGNS/CGNS/issues/976) so the decision is not lost
between meetings.

---

### Interactions between the decisions (context retained from deliberation)

**Implementation effort is not a decision factor, and neither is compatibility.** Nothing in
CPEX-45 has been released. Verified 2026-07-29: `cg_sol_interpolation_order` and
`InterpolationOrders` appear **zero** times on both `origin/master` and `origin/develop`, and no
released CGNS version writes `GridLocation` value 9. Every name under discussion exists only on
`CPEX45_high_order_wip`. There are therefore no archival files, no shipped APIs, and no
downstream users to protect, and each of these questions should be settled on what is correct
for the standard.

**D-02 and D-03 are both purely naming questions.** In both the draft keeps the existing name,
and in both the choice is unconstrained by anything already shipped. The one substantive
difference is not effort: "order" is the term used in the v2 text the Committee has already
approved, so renaming in D-03 means the v3 amendment departs from approved wording, whereas
`InterpolationPoints` is itself a v3 addition with no v2 precedent. If both are taken up in one
session, a decision on either must not be read as a decision on the other.

**D-01 has a consequence for C-04.** The `cgnscheck` change recorded in C-04 follows from the
option-1 placeholder, so options 2 and 3 would each mean revisiting it. Noted for tracking, not
as an argument for option 1.

**One spec claim currently outruns the implementation.** §Lagrange Control Point Distribution
states that `cgnscheck` compares the stored coordinates against the named distribution. It does
not — see C-04. Whichever way D-01 goes, either that check gets implemented or that sentence
gets softened; leaving both as they are ships a spec that promises absent behaviour.

---
