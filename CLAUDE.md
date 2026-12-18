# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this is

An [OGC Building Blocks](https://opengeospatial.github.io/bblocks/) register publishing modular
JSON Schema components for Deep-time Digital Earth (DDE) metadata. There is no application code —
the deliverables are schemas, JSON-LD contexts, and the generated register at
https://usgin.github.io/ddeBuildingBlocks/. Everything is JSON Schema 2020-12 over schema.org terms
in JSON-LD.

## Remotes — GitHub is primary here, unlike the sibling DDE repos

| Remote | URL | Role |
|---|---|---|
| `origin` | `github.com/usgin/ddeBuildingBlocks` | **Primary.** Push here. |
| `gitlab` | `code.axiomearth.ai/Steve_Geonetwork/ddeBuildingBlocks` | Backup copy, added 2026-11-13. |

The other two DDE repos (`dde-geonetwork2026`, `dde-metadata`) make the DDE GitLab normative and keep
GitHub as the mirror. **This one is the other way round, on purpose.** GitHub is not merely hosting
it — two things that only exist on GitHub produce the deliverable:

- `.github/workflows/process-bblocks.yml` calls OGC's reusable workflow
  `opengeospatial/bblocks-postprocess/.github/workflows/validate-and-process.yml@master` with
  `contents: write`, so the register's generated artifacts are built and committed by GitHub Actions.
- `.github/workflows/deploy-viewer.yml` publishes the viewer and register to GitHub Pages at
  `https://usgin.github.io/ddeBuildingBlocks/`, which is the URL consumers resolve.

A push to `gitlab` therefore builds nothing and publishes nothing. Treat that remote as a backup:
push `origin` first, then `gitlab`. If `main` ever differs between them, GitHub is correct and the
published register follows GitHub. Flipping the roles would need a `.gitlab-ci.yml` that reproduces
the bblocks-postprocess step and somewhere other than GitHub Pages to publish to — and the published
URLs are already baked into consumers, including this repo's own `$ref`s to CDIF.

## Two-layer architecture

The whole repo is one composition pattern, and understanding it explains every file:

- **`_sources/DDEproperties/`** — *property* building blocks. Each defines a slice of DDE-specific
  constraints (`ddeCore`, `ddeResourceType`, `ddeActivity`, `ddeGeographicDataset`, `ddeImagery`).
  **None of them declares a conformance URI** — see below.
- **`_sources/profiles/DDEProfiles/`** — *profile* building blocks, one per DDE resource type. Each
  composes property blocks and pins `schema:additionalType` to the codelist terms valid for that type.

Composition is plain JSON Schema: `allOf` with a relative `$ref` to another block's `schema.yaml`,
plus `$defs` entries holding absolute URL `$ref`s to the CDIF repo. Conditional composition uses
`if`/`then` on a codelist term — e.g. `DDEDataset` pulls in `ddeGeographicDataset` only when
`schema:termCode` is `geographicDataset`. `DDEImage` does the same for `map`.

Constraints are expressed almost entirely as `contains` + `minContains` over arrays of
`schema:DefinedTerm`, keyed on `schema:inDefinedTermSet` naming a DDE codelist:
`dde:codelist/{ResourceTypeCode, TopicCategoryCode, AcquisitionTypeCode, ServiceTypeCode}`. When
adding a resource-type profile, copy an existing one and change the `enum` of allowed `termCode`s —
the surrounding boilerplate is deliberately uniform.

`archive/deprecated/` holds superseded blocks (`DDEService`, `ddeServiceInfo`, `ddeCatalogRecord`);
it is outside `_sources/` so the postprocessor ignores it.

## Conformance URIs live on the profiles, one per profile

A DDE profile is what a *document instance* conforms to, so each one pins its own
`https://w3id.org/cdif/dde/1.0/{profileName}`, where `{profileName}` is the register name
verbatim — `DDEDataset`, `DDEImage`, `DDECollection`, and so on. The constraint is a bare
`contains` over `schema:subjectOf`/`dcterms:conformsTo`, the placement CDIF itself uses in
`cdifCore`, `cdifManifest` and `cdifProvenance`. Nothing restates that the array exists:
`cdifCore` already requires `schema:subjectOf` and `cdifCatalogRecord` already requires
`dcterms:conformsTo` and types its items as `objectReference`.

Pins compose, because each is a separate `contains` over the same array. A `DDECollection`
record therefore carries three — `cdif/core/2.0`, `cdif/manifest/2.0` and
`cdif/dde/1.0/DDECollection` — and dropping any one of them fails validation. Verified that way
2026-11-15 (against 1.1; the CDIF pins moved to 2.0 on 2026-11-17, commit `7bcd8d4`).

Each profile also carries a `conformance.json` (CDIF conformance-declaration 0.2), which CDIF
validation processing needs. They were generated from `schema.yaml` by a tool outside this repo and
still describe themselves as "DRAFT … not reviewed"; keep them in step when a profile's resource-type
codes or CDIF pins change.

**Property blocks declare none.** Until 2026-11-15 `ddeCore` pinned
`https://w3id.org/cdif/bbr/metadata/DDEproperties/ddeCore` through a `ddeCatalogRecord`
wrapper. That was wrong twice over: it was a register path with no version in it, and it
asserted conformance to a building block rather than to a profile. `ddeCatalogRecord` existed
only to carry that pin, so it is now in `archive/deprecated/` and `ddeCore` inherits
`schema:subjectOf` from `cdifCore` unchanged.

The new URIs are **not yet registered at w3id.org** — that is a separate pull request against
the `perma-id/w3id.org` repository, outside this one. They work as identifiers in the meantime;
they just will not resolve.

Two gaps, pre-existing: `DDEWebAPI` has neither a `description.md` nor a `rules.shacl`, so it is
the one profile with no SHACL conformance warning and no register prose. And every profile's
`description.md` says it "Extends DDEDiscovery" while the schemas all `$ref` `ddeCore` directly.

## Source of truth and the generated chain

Each block directory holds hand-edited and generated files side by side. **Only `schema.yaml` and
the `.md`/`.jsonld`/example files are edited by hand:**

| File | Status | Produced by |
|---|---|---|
| `schema.yaml` | **source of truth** | hand-edited |
| `bblock.json`, `description.md`, `context.jsonld`, `examples.yaml`, `example*.json`, `rules.shacl` | source | hand-edited |
| `{blockName}Schema.json` | generated | `tools/regenerate_schema_json.py` |
| `resolvedSchema.json` | generated | `tools/resolve_schema.py` |
| `vendor/remote/`, `vendor/remote-lock.json` | generated | `tools/resolve_schema.py --refresh-remote` |
| `vendor/shapes/`, `vendor/shapes-lock.json` | generated | `tools/validate_examples.py --refresh-shapes` |
| `build/` | generated | CI (`bblocks-postprocess`), committed back to `main` |

The two vendor trees have separate locks on purpose: `resolve_schema.py --refresh-remote` rewrites
`vendor/remote-lock.json` from whatever it fetched, so shape pins kept in the same file would be
dropped the next time anyone re-pinned the schemas.

After editing any `schema.yaml`, regenerate both derived files or the published register goes stale
against the source.

`validate_examples.py` validates against the committed `resolvedSchema.json` by default, so a run is
deterministic and offline. `--live` re-resolves `schema.yaml` instead. Either way it refuses to
validate against a schema containing unresolved `$ref` placeholders — see below. It runs **two
layers**: JSON Schema and SHACL. The register checks both, so a change that satisfies the schemas can
still be wrong.

Do not hand-edit anything under `build/`. The CI postprocess job rewrites it and commits over your
changes ("Building blocks postprocessing" commits on `main` are the bot).

## Commands

```bash
python tools/regenerate_schema_json.py
```

Rewrites every `{blockName}Schema.json` from its `schema.yaml` (YAML→JSON plus `$ref` path rewriting).

```bash
python tools/resolve_schema.py --all
```

Re-inlines every `resolvedSchema.json`. Single block: `python tools/resolve_schema.py ddeCore`
(profiles only — a property block needs `--file _sources/DDEproperties/<name>/schema.yaml`). Writing
in place is the default; `--stdout` prints instead. **No network:** remote `$ref`s are read from
`vendor/remote/`, so this works offline and refuses to write a schema whose refs did not resolve —
a degraded artifact must not replace a good one.

```bash
python tools/resolve_schema.py --all --refresh-remote
```

The only command that touches the network. Fetches each remote `$ref`, rewrites `vendor/remote/`,
re-pins `vendor/remote-lock.json`, and prints `CHANGED upstream:` for anything that moved. Run it
deliberately; the diff to `vendor/` is the record of what upstream did.

```bash
python tools/validate_examples.py
```

Validates every `example*.json` against its block's **committed `resolvedSchema.json`** — this repo's
closest thing to a test suite, and offline. `--live` re-resolves from `schema.yaml` instead (still
offline, via `vendor/`); both should agree. `--verbose` for per-file results, `--filter ddeCore` to
narrow to one block (the filter matches on path, and is the way to "run a single test" here).

An unresolved `$ref` becomes `{"$comment": "failed to fetch URL: …"}`, which is an empty schema that
accepts anything. The suite therefore reports `UnresolvedRefs` as an **error** rather than a pass —
if you see that, `vendor/` is missing or incomplete and the fix is `--refresh-remote`.

Two cliffs make older green runs meaningless: a run before **2026-10-09** predates the
`UnresolvedRefs` check, and one before **2026-10-10** did not check SHACL at all.

### The SHACL pass

Every run ends with a line like:

```
SHACL: 0 violation(s), 14 warning(s), 1 info across 17 example(s) [15 local + 36 vendored shape files]
```

`sh:Violation` fails the run; `sh:Warning` and `sh:Info` are CDIF recommendations, reported but not
fatal. `--no-shacl` skips the pass; `--refresh-shapes` re-fetches and re-pins the shapes (the URL set
is derived from `vendor/remote-lock.json` — the `rules.shacl` beside each vendored schema — so
vendoring a new remote block brings its shapes along; not every block has one).

**It needs `rdflib` and `pyshacl`, and this repo has no dependency manifest.** Without them the pass
prints a notice and is **skipped**, so `17 passed` can be read as a clean bill of health for a layer
that never ran. Check the `SHACL:` line is present before believing a green run; if the shape count
reads `0 vendored`, remote blocks' rules are not being applied either.

Three details in the implementation are load-bearing and look like candidates for simplification.
They are not:

- **One graph per `rules.shacl`, never a union.** The registers reuse shape URIs across files, so a
  merged graph lands two `sh:path` on one `PropertyShape` and pyshacl rejects the whole graph with a
  `ShapeLoadError`.
- **Shapes scoped to each block's `$ref` closure**, not every file available. Unscoped,
  `additionalProperty`'s rules fire on blocks that never reference it and manufacture violations the
  published register does not report — `ddeCore` went from 0 to 2 violations and 2 to 22 warnings.
- **An example with no inline `@context` is uplifted with the block's `context.jsonld`.** Without it
  rdflib keeps `schema:propertyID` as a *relative* IRI: the triple count looks healthy, every shape
  targeting `http://schema.org/…` matches nothing, and two examples report clean while the register
  fails them.

Local output matches `bblocks-postprocess` exactly on this register, which is the test that these
three are right. If a change makes local and CI disagree, suspect one of them.

```bash
python tools/augment_register.py
```

Adds `resolvedSchema` URLs to `build/register.json`. Run after a CI build, not before.

Local full build (matches CI, needs Docker):

```bash
docker run --pull=always --rm --workdir /workspace -v "$(pwd):/workspace" ghcr.io/opengeospatial/bblocks-postprocess --clean true --base-url http://localhost:9090/register/
```

`.gitignore` already covers `build-local/` and `.volumes` for this pattern.

## Cross-repo dependency on CDIF

DDE blocks extend CDIF ones. `bblocks-config.yaml` imports the CDIF register
(`cross-domain-interoperability-framework.github.io/metadataBuildingBlocks/build/register.json`), and
`$defs` reference CDIF schemas by **published GitHub Pages URL**, not by relative path:

```yaml
$defs:
  CdifMandatory:
    $ref: https://cross-domain-interoperability-framework.github.io/metadataBuildingBlocks/_sources/profiles/cdifProfile/cdifCore/schema.yaml
```

Those URLs are **vendored and pinned**: a copy of each lives under `vendor/remote/` (43 schemas as of 2026-12-18 — the
transitive closure, since CDIF's blocks `$ref` each other) with its SHA-256 in
`vendor/remote-lock.json`. Resolution reads the vendored copy, so an upstream restructure no longer
breaks a build silently; it shows up the next time someone runs `--refresh-remote`, as a lock diff.

Consequences worth knowing before debugging a resolution failure:

- If resolution fails with `failed to fetch URL`, the ref is **not vendored**, not necessarily moved.
  Run `--refresh-remote` before hunting for a rename.
- Editing `vendor/` by hand is reported: the digest check prints `does not match remote-lock.json`.
- A local clone of CDIF sits at `../metadataBuildingBlocks`. Since 2026-10-22 its single remote
  `origin` is CDIF itself (`Cross-Domain-Interoperability-Framework/metadataBuildingBlocks`): the
  `usgin` fork it used to point at was archived and so read-only, and the duplicate `cdif` and
  `upstream` remotes were removed. Use `git -C ../metadataBuildingBlocks fetch origin` — older notes
  and commit messages in this repo say `cdif/main`, which no longer exists as a ref. On 2026-12-18
  it was checked out on `fix/corediscovery-minimal-example`, **416 commits behind** `origin/main`
  and 0 ahead (nothing unpushed). Prefer the vendored copies in this repo, which are what
  resolution actually uses.
- **NEVER push to CDIF `metadataBuildingBlocks` directly. It is always a pull request.** This holds
  even though the account has ADMIN on that repository and `origin` there points straight at it,
  which together make an accidental `git push origin main` both possible and permanent. Tool changes
  alter validation behaviour for every register that consumes CDIF — the `UnresolvedRefs` check turns
  a previously green suite red wherever `vendor/` is unpopulated — so they need review by CDIF, not a
  push from a downstream repo. Work on a branch and open a PR.
- That clone's `origin` therefore carries a **push guard**: its push URL is set to the literal
  `no-push`, so `git push` fails with "repository does not exist" while `fetch` works normally. That
  is deliberate, not a broken remote — do not "fix" it by restoring the push URL. To raise a PR, add
  a separate remote for a pushable fork and push the branch there, leaving `origin` fetch-only. As of
  2026-10-22 no such fork exists: `usgin/metadataBuildingBlocks` is archived, so one has to be
  unarchived or created first.
- **Every file in `tools/` except `augment_register.py` is a copy, not an original** —
  `resolve_schema.py`, `regenerate_schema_json.py`, `validate_examples.py`, `bb_examples.py` and
  `bb_locate.py` are all in `sync_resolve_schema.py`'s `TOOLS`. `bb_locate.py` serves the geochem
  layout and does nothing here; it is synced along anyway. `bb_examples.py` matters: it makes
  `examples.yaml` the authoritative list of a block's examples, with the `example*.json` glob only a
  fallback, and `validate_examples.py` imports it at module level. The canonical versions live in `../metadataBuildingBlocks/tools/`. Fix
  them there and run `python tools/sync_resolve_schema.py --apply` **from that repo**; editing them
  locally means the next sync overwrites your fix.
- **Only sync from an up-to-date canonical clone.** The sync overwrites every listed file, so running
  it from a stale clone downgrades them — in September it silently reverted a drift-check flag, and
  in October a sync from the then-343-behind clone would have removed vendoring support entirely.
  **As of 2026-12-18 the clone is stale again (416 behind), so a sync from it is unsafe** until it is
  checked out on an updated `origin/main`. Check `fetch origin` first, and when it is behind, copy the
  single intended file by hand and say so in the commit message.
- `sync_resolve_schema.py`'s `TARGETS` also lists `geochemBuildingBlocks`, whose GitHub repo is
  **archived** — tool changes synced there cannot be pushed.

## Conventions

- **Identifier prefix** `dde.bbr.metadata.` (from `bblocks-config.yaml`) maps to source paths —
  `dde.bbr.metadata.profiles.DDEProfiles.DDEDiscovery` ⇄ `_sources/profiles/DDEProfiles/DDEDiscovery`.
- **`@type` values are arrays**, so schemas test them with `contains`, never `const` directly.
- **JSON-LD prefixes** are declared per block in `context.jsonld` and repeated in `examples.yaml`:
  `schema:` → `http://schema.org/`, `dde:` → `https://www.ddeworld.org/resource/`, plus `dcterms:`.
- `schema-oas30-downcompile: True` is set, so schemas must stay expressible in OpenAPI 3.0.
- `tests.yaml` exists in each block but is empty (`[]`); example validation carries the load.

## CI

`.github/workflows/process-bblocks.yml` calls the shared OGC
`bblocks-postprocess/validate-and-process.yml` on every push to `main`, which validates the register
and commits regenerated `build/` output back. `deploy-viewer.yml` then publishes the custom viewer to
GitHub Pages on that workflow's success.

## Current state (2026-12-18)

Re-pinned to the mBB snapshot of 2026-12-18. `python tools/validate_examples.py` reports
**17 passed, 0 failed** with **0 SHACL violations** (14 warnings, 1 info — all advisory), and
`--live` agrees. Keep it there: run the suite before and after any change.

**CI validates against upstream's live shapes, not `vendor/`**, so when CDIF changes, the register
goes red before the local suite does. On 2026-12-18 a push with no schema changes took the register
from 1 failed block to 7, purely on mBB's 2026-12-14/16 SHACL changes. To see what CI will see
without touching `vendor/`, run `--refresh-shapes` in a throwaway `git worktree`.

`.gitattributes` (`* text=auto eol=lf`, added 2026-12-18) stores text as LF. Before it, with
`core.autocrlf` on, regenerated `resolvedSchema.json` files listed as modified while their blob
matched HEAD. If that recurs, `git add` the files refreshes the stale index entry and stages
nothing. The `build/**/_visited_properties.tsv` files are still CRLF in the index; leave them to CI.

**A `build/tests/**/*.validation_failed.txt` file now means a real failure.** Until 2026-12,
`bblocks-postprocess` marked a report failed on *any* SHACL result, so a dozen reports were
"failed" on warnings and info alone. Since the 2026-12-18 build it fails only on violations or
schema errors: all 21 reports are `validation_passed`, and warnings appear inside them. The
register-wide verdict is `summary` in `build/tests/report.json` (16/16 passed on 2026-12-18).

URI-valued `schema:propertyID`s are written `{"@id": …}` (`ddeCore`, `DDEDiscovery`, `DDEDocument`,
`DDESemanticResource`), as `additionalProperty`'s `PropertyIDUriShouldBeIRIShape` requires — a
Violation since mBB 2026-12. Until then they had to stay literals, because `cdifCore`'s identifier
shape required `sh:datatype xsd:string`; upstream now accepts `sh:or (string, IRI)` there.
`DDEDiscovery/rules.shacl` carries its **own copy** of that identifier shape and had to be
updated to match — local copies of CDIF shapes go stale silently, so check them when CDIF changes.

`DDEDiscovery`'s `schema:propertyID` value `"Wikidata"` is a free label, does **not** match the
URI/CURIE pattern, and stays a string.

Aligned with CDIF 2.0 (mBB snapshot of 2026-12-18), pinned in `vendor/remote-lock.json` and `vendor/shapes-lock.json`.
The 2026-10 resolve picked up an upstream refactor of the reference and concept types — every
block's `$defs` changed name even where constraints did not:

| was | now |
|---|---|
| `cdifConcept` | `Concept` |
| `Relation` | `DcatRole` |
| `cdifConceptOrTermOrString` | `LabeledLink_cdifConceptOrTermOrString` |
| `cdifDataType/cdifReference` | retired 2026-09-23, folded into `labeledLink` |

### Shapes CDIF changed, worth knowing before writing an example

These broke every example at once and will break the next one written from an old template:

- `@context` must declare `schema`, `dcterms`, `dcat`, **and `prov`**, each with an exact const value.
- `schema:subjectOf.schema:additionalType` takes `[{"@id": "dcat:CatalogRecord"}]` — an object, not
  the bare string.
- `schema:subjectOf.dcterms:conformsTo` must contain `https://w3id.org/cdif/core/2.0` (no trailing
  slash). The current DDE pair is that plus `https://w3id.org/cdif/discovery/2.0`, and the profile's
  own `https://w3id.org/cdif/dde/1.0/{profileName}`.
- **Labelled links are valid again — do not "fix" them into bare `@id`s.** For about three weeks
  `cdifReference` required `dcat:Relationship` *and* `schema:CreativeWork` in `@type` under an
  `allOf`, which made every labeled link unsatisfiable; upstream removed that mandate on 2026-09-08
  (their note: it "broke every schema:license example that followed schema.org's own advice") and
  retired `cdifReference` into `labeledLink` on 2026-09-23, where the two co-types are now an
  `anyOf`. So `{"@type": ["schema:CreativeWork"], "schema:name": …, "schema:url": …}` validates for
  `schema:license`, `schema:conditionsOfAccess` and `schema:documentation`, and carrying the name is
  what schema.org and `cdifCore`'s own description recommend. `schema:url` is required when `@type`
  includes `schema:CreativeWork`. A plain string or `{"@id": <uri>}` is still valid.
- `time:hasTRS` is a string URI or `{"@id": …}`. A named-era bound (`time:intervalStartedBy`,
  `time:intervalFinishedBy`) must be `{"@id": …}`, and a `time:hasEnd`/`time:hasBeginning` beside it
  needs `time:inTimePosition` (or `time:inXSDDate`).
- `schema:relatedLink` LinkRoles require `schema:target` (prefixed — a bare `target` key fails).
- A dataset with `schema:hasPart` must also carry `schema:Collection` in `@type`.
- CDIF webAPI's `schema:serviceType` and `schema:termsOfService` are **arrays**; `DDEWebAPI`
  constrains `serviceType` with `contains` + `minContains`.
- `prov:wasDerivedFrom` items are a string or `{"@id"}` only — `additionalProperties: false`, so no
  `@type`/`schema:name` alongside.
- `schema:instrument` sits directly on the activity (not inside `prov:used`, whose role-keyed
  wrappers CDIF no longer accepts) and is an **array**. Each item's `@type` must contain
  `schema:Product` (`schema:Thing` allowed, no longer required), and its `schema:additionalType`
  array must contain exactly one Wikidata kind term, written as the entity IRI:
  `https://www.wikidata.org/entity/Q3099911` for an instrument.

### Checking against CDIF

To read what a DDE schema actually resolves against, read the vendored copy — it is the same bytes
resolution uses, and needs no network:

```bash
cat vendor/remote/cross-domain-interoperability-framework.github.io/metadataBuildingBlocks/_sources/profiles/cdifProfile/cdifCore/schema.yaml
```

To ask what upstream serves *today* — a different question, and the one to ask before re-pinning:

```bash
curl -sS https://cross-domain-interoperability-framework.github.io/metadataBuildingBlocks/_sources/profiles/cdifProfile/cdifCore/schema.yaml
```

CDIF's `exampleCdifCoreComplete.json` beside it is the best reference for what a valid instance looks
like. The CDIF schemas carry unusually long comments explaining *why* a constraint is shaped as it is,
often naming the date and the breakage that prompted it — read them before working around a
constraint, because the workaround may already be obsolete.
