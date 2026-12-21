# Exporting the shared examples into the public reference

## 21 December 2026 export

The reference includes 1,189 example documents, 1,363 function contracts and 95 palette folders. The export checks 4,986 files. The Windows registry round trip is included in Connectivity.

## 19 December 2026 export

The catalogue contains 1,188 example documents, 1,363 function contracts and 95 palette folders. The export checks 4,984 files, including the reviewed Raspberry Pi instructions and simulation inputs. Keep each companion file next to its example.

## December 2026 export

The export contains 1,171 example documents, 1,201 function contracts and
75 palette folders. It checks 4,597 files. Use the commands below to
regenerate the reference from the matching catalogue and example index.
The verification checks file contents, icons and links. Run each program
on its declared backend to check the expected result.

## November 2026 export

The public example catalogue contains 1,169 downloadable documents. The export checks 4,254 files, including the shared function and folder reference. Its read-only check verifies content, icon bytes and generated links. The corpus includes 911 function or editor-object entries in 72 palette folders. To reproduce the export, point `--source` and `--examples-index` at the matching Studio catalogue and FROG example index. The function pages for the loop conditions, Variant conversions, named cluster operations and queue access link directly to the [error wiring walkthrough](../docs/interface/error-variant-loop.md).

## Refresh checked on 26 October 2026

The current export has 2,693 generated artifacts, 625 example documents,
678 active function contracts and 18 families. The 625 downloads were refreshed
from the canonical corpus; their previous/current hashes and icon-only JSON
comparison are recorded in `assets/examples/icon-refresh-2026-10-26.json`.
The historical 25 October runtime snapshot is unchanged and is not a new
execution certificate for the changed artwork.

The final read-only export check reports zero stale files. The independent
integrity check verifies 632 exact copies, 1,259 ownership hashes and 2,521
case-exact paths, with no private path in the 2,693 generated files. The isolated
tests report 17 passed and one real-symlink test skipped for Windows privilege
error 1314; JavaScript syntax passed. The first test attempt could not create
fixtures in the sandbox temporary directory; the successful run uses a separate
allowed temporary root without changing the tests' assertions.

Nine rendered routes, example search and theme switching were checked in a
temporary local site using the existing Playwright/Chrome installation, with
1440×1000 and 390×844 views, no console or HTTP errors. Static checks found no
broken target among 260 links in the updated guides/navigation. This is
documentation QA; no native application build or regression suite was run.

Local `proof/` diagnostics remain excluded from publication. The older evidence
and export history below retain their original dates and scope.

The [help exporter](export_studio_help.py) reads the existing canonical
`FROG/Examples/index.v1.json`. [The projection module](studio_examples.py)
creates example pages, attaches them to function pages through `catalog_ids`,
and copies the declared files without changing their bytes. It neither runs
Studio nor establishes an operator or backend contract.

Run from this repository after the actual corpus has been generated:

```text
python tools/export_studio_help.py --source ../FROG-STUDIO/native-portable-engine --examples-index ../FROG/Examples/index.v1.json
python tools/export_studio_help.py --source ../FROG-STUDIO/native-portable-engine --examples-index ../FROG/Examples/index.v1.json --check
python -m unittest discover -s tools -p test_export_studio_examples.py -v
node --check assets/docs.js
```

The default index path is the same sibling `FROG/Examples/index.v1.json`.
A missing, invalid or empty index fails before writing any documentation.
Tests use isolated temporary fixtures; they never create a replacement index
in the canonical corpus.

## Generated files and boundaries

- `docs/examples/index.md` and `docs/examples/<id>.md`: explanations, exact
  expected values, mode, profile, backend requirements and download links.
- `docs/reference/studio-draft-examples.md`: the distinction between the
  Studio Draft envelope and public FROG Source, with no implicit conversion.
- `assets/examples/index.v1.json`: the unchanged input index, also read by
  the existing documentation search.
- `assets/examples/<original-relative-path>`: actual `.frog` and declared
  dependencies, retaining their relative layout.
- `assets/examples/LICENSE`, optional `NOTICE`: the canonical corpus
  repository's license and notices.
- `assets/examples/.export-owned.json`: generated-file ownership and hashes
  only; it is not an example or semantic registry.

Only `.frog` dependencies and the declared
`Native/lib/frog-example-native-library.dll` are currently admitted for
redistribution. The latter requires the existing C source, header, CMake
recipe and README alongside it. Other libraries, archives, developer SDKs
and private preparation packs are refused. Personal absolute paths and
private source URLs are refused, including embedded paths in binary data;
they are never silently removed from the copied file.

Before deleting obsolete example output, the exporter checks its previous
ownership record, confined path and exact hash. Unknown files remain alone;
locally edited obsolete output causes an explicit error. Resolved output
paths cannot redirect through a link. A retained path whose spelling changes
only by case is not unlinked when both names identify the same physical file,
as on Windows; its previous ownership hash is still checked. `--check` compares all generated bytes
and links without writing, deleting or repairing files. Existing function
page and icon export rules remain in the same exporter.

## Validation performed on 25 October 2026

The isolated Python suite ran **18 tests: 17 passed, 1 skipped**. It covered
exact file/dependency/license copies, aliases, integer lexemes above 2^53,
profile mismatch, negative-case prose, context-dependent expected values,
read-only deterministic checks, missing index, invalid paths, unknown
dependencies, ownership/hash checks, preservation of manual files, and
case-only path migrations without deleting retained files or losing the
protection for local edits.
The real symlink creation test was skipped because this Windows host denied
the required privilege (`WinError 1314`). Its path-resolution guard also has
an independently executed unit test; this does not replace the skipped
filesystem scenario. `node --check assets/docs.js` passed.

The complete canonical corpus was then generated and exported locally: **625
example documents**, included in **2,693 generated artifacts**. A second real
`--check` passed with **zero changed or stale files** and all generated links
resolved. An independent comparison checked **632 copied files** against the
canonical originals and **1,259 owned files** against their recorded hashes,
with no differences. After the canonical Numeric/Mathematics path spelling
was normalized, the public export was regenerated: 72 outputs changed and a
second `--check` again found zero differences. An independent check also
verified **2,521 case-exact paths** across the canonical files, public copies
and ownership records. The current canonical and exported index SHA-256 is
`4d70d9b7bc7b8da45d42d191542c2ad0cbda7528323510fbef44608754ef3e1e`.

An earlier C sample DLL contained an absolute personal PDB path and was refused.
The build owner rebuilt that target with a portable PDB reference. The final
export's **2,693 deliverable files** passed the private-path scan, including
the binary's ASCII and UTF-16 strings. The exporter did not patch the binary.
The library is accompanied by its original C source, header, build recipe and
the canonical FROG repository license.

These documentation checks do not count as native example execution, a Studio
regression gate or rendered browser verification. No push or site deployment
was performed. The local command results and independent integrity report are
retained under `proof/public-examples-canonical-*` and
`proof/public-examples-normalized-*`. The latter integrity check can be
repeated with `python proof/check_public_examples_integrity.py`.

The separately dated `assets/examples/validation-2026-10-25.json` records the
measured runner-18 outcomes: 625 documents and 1,219 checks. It is derived from
the verified report lists and keeps their hashes, index hash and runner hash.
It contains no expected values or function contracts and is not part of the
canonical index. `proof/export_validation_snapshot.py` checks those sources
and public document hashes before writing it. The manual checkpoint page
explains the results without treating them as universal operator coverage.

The runner-18 refresh exported the five widened I64/U64 example Front Panels
from the current canonical corpus. Only those five `.frog` copies and their
ownership record changed (six generated artifacts); the canonical index hash
remains unchanged. The repeated `--check` found zero stale artifacts. All 632
exact copies, 1,259 ownership hashes and 2,521 case-exact paths passed again.
The validation snapshot now names all 18 runner-18 reports and their current
source hashes, with 1,219 PASS results. The isolated suite again produced
17 PASS and the same WinError 1314 symlink SKIP; JavaScript syntax and privacy
checks also passed. This refresh remains a local export, with no deployment.
