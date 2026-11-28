# PATCHES.md — how this fork diverges from upstream

Fork: `wbic16/STITCHplusplus` of `hgarrereyn/STITCHplusplus`
Fork base: `945ef8b1d50fd6c8d90932849c05e71ee006f27e` (upstream `main` at fork time, 2026-11-27)
Change set: minimization passes 1–2, EE 1198–1199 (2026-11-27) — task `34.6.5/7.6.8/6.5.11`
Working record: `minimize.phext` (SQ-hosted on aletheia-core, `~/work/stitchplusplus-minimize/`) — this file is rendered from it.

Upstream authorship and attribution are unchanged: README, the paper citation, and LICENSE (MIT) stand exactly as upstream published them. This patch set removes 413 files (2189361 B) in the four classes below and modifies two files: `.gitignore` and `.dockerignore` each lose only their `website/` lines (decision D7), which named a tree removed in D2. No other upstream file's contents are modified. Two documentation drifts are recorded, not repaired: README's badges/release text describe the GitHub Actions flow removed in D1 (F2), and README.md:20 links to `projects/README.md`, removed in D4.

## Scope note — seed data untouched

Per Will's direction (2026-11-27): the SEED-DATA category — 3,593 files of fuzzing seed corpora, principally under `projects/*/harness/data/`, plus seed files under `examples/` — is out of scope for the minimization review and is **untouched** by this patch set: no seed file is added, modified, or deleted. The seed files under `projects/` remain in place even though the harness trees around them are removed in D4. A post-cut manifest diff against the EE 1197 categorization verifies this (seed section identical).

## Removed — GitHub Actions workflows (`.github/`, 5 files, 26335 B)

Decision D1 — minimize.phext `1.1.1/1.3.1/1.1.1`

Standing rule (Will): never GitHub Actions; all CI runs on ranch Jenkins. These are GitHub-hosted workflow definitions (ci, docs, images, publish-pypi, publish-testpypi). Nothing in the package code, pyproject.toml, or the packaging config references .github/: the wheel packages/force-include tables and the sdist include list in pyproject.toml contain no .github entry. Removing them changes no shipped artifact.

| File | Bytes |
|---|---:|
| `.github/workflows/ci.yml` | 8800 |
| `.github/workflows/docs.yml` | 1245 |
| `.github/workflows/images.yml` | 6684 |
| `.github/workflows/publish-pypi.yml` | 6085 |
| `.github/workflows/publish-testpypi.yml` | 3521 |

## Removed — documentation website (`website/`, 215 files, 695319 B)

Decision D2 — minimize.phext `1.1.1/1.3.1/1.1.2`

website/ appears in neither the wheel force-include table nor the sdist include list in pyproject.toml — it ships in no artifact. It is the Astro/Starlight documentation site, published to GitHub Pages by .github/workflows/docs.yml, itself cut in D1. [project.urls] Documentation points at https://stitch.c.mov/ (upstream's site), not at this tree. No package code references website/.

| File | Bytes |
|---|---:|
| `website/README.md` | 1800 |
| `website/astro.config.mjs` | 5614 |
| `website/package-lock.json` | 216617 |
| `website/package.json` | 455 |
| `website/public/favicon.svg` | 262 |
| `website/public/og-image.png` | 127038 |
| `website/scripts/sync-reference.mjs` | 4129 |
| `website/src/agent-guide.ts` | 827 |
| `website/src/assets/icons/cplusplus.svg` | 1143 |
| `website/src/assets/icons/go.svg` | 8965 |
| `website/src/assets/icons/java.svg` | 1540 |
| `website/src/assets/icons/javascript.svg` | 1144 |
| `website/src/assets/icons/objectivec.svg` | 871 |
| `website/src/assets/icons/python.svg` | 2300 |
| `website/src/assets/icons/ruby.svg` | 8328 |
| `website/src/assets/icons/rust.svg` | 5912 |
| `website/src/assets/icons/swift.svg` | 1294 |
| `website/src/components/CrashCard.astro` | 3674 |
| `website/src/components/Faq.astro` | 5257 |
| `website/src/components/Footer.astro` | 987 |
| `website/src/components/HarnessSpec.astro` | 13155 |
| `website/src/components/Hero.astro` | 5988 |
| `website/src/components/Landing.astro` | 2890 |
| `website/src/components/Lang.astro` | 250 |
| `website/src/components/LangButtons.astro` | 1577 |
| `website/src/components/LangSelect.astro` | 608 |
| `website/src/components/PageTitle.astro` | 629 |
| `website/src/components/RunOutput.astro` | 1160 |
| `website/src/components/StitchGraph.astro` | 3426 |
| `website/src/components/ThemeSelect.astro` | 3936 |
| `website/src/components/code.ts` | 5120 |
| `website/src/components/glyph.ts` | 5636 |
| `website/src/components/lang-state.ts` | 615 |
| `website/src/components/languages.ts` | 395 |
| `website/src/components/program.ts` | 7774 |
| `website/src/components/showcase.ts` | 8446 |
| `website/src/components/trace.ts` | 3023 |
| `website/src/content.config.ts` | 577 |
| `website/src/content/docs/guide/concepts.mdx` | 20157 |
| `website/src/content/docs/guide/index.mdx` | 4001 |
| `website/src/content/docs/guide/install.mdx` | 2294 |
| `website/src/content/docs/guide/tutorial/checks.mdx` | 12234 |
| `website/src/content/docs/guide/tutorial/library.mdx` | 5499 |
| `website/src/content/docs/guide/tutorial/probe.mdx` | 2288 |
| `website/src/content/docs/guide/tutorial/project.mdx` | 5242 |
| `website/src/content/docs/guide/tutorial/reproducers.mdx` | 6550 |
| `website/src/content/docs/guide/tutorial/stubs.mdx` | 10750 |
| `website/src/content/docs/guide/tutorial/triage.mdx` | 3446 |
| `website/src/content/docs/index.mdx` | 273 |
| `website/src/pages/agents/[name].raw.md.ts` | 399 |
| `website/src/pages/llms.txt.ts` | 479 |
| `website/src/showcase/cpp/harness.txt` | 1607 |
| `website/src/showcase/cpp/trace.txt` | 4609 |
| `website/src/showcase/go/harness.txt` | 1455 |
| `website/src/showcase/go/trace.txt` | 807 |
| `website/src/showcase/java/harness.txt` | 1362 |
| `website/src/showcase/java/trace.txt` | 739 |
| `website/src/showcase/javascript/harness.txt` | 1354 |
| `website/src/showcase/javascript/trace.txt` | 792 |
| `website/src/showcase/objc/harness.txt` | 1477 |
| `website/src/showcase/objc/trace.txt` | 3302 |
| `website/src/showcase/python/harness.txt` | 1159 |
| `website/src/showcase/python/trace.txt` | 774 |
| `website/src/showcase/ruby/harness.txt` | 1150 |
| `website/src/showcase/ruby/trace.txt` | 1092 |
| `website/src/showcase/rust/harness.txt` | 1290 |
| `website/src/showcase/rust/trace.txt` | 872 |
| `website/src/showcase/swift/harness.txt` | 1490 |
| `website/src/showcase/swift/trace.txt` | 3777 |
| `website/src/styles/custom.css` | 10173 |
| `website/src/styles/landing.css` | 22485 |
| `website/src/tutorial-output/cpp/build.txt` | 248 |
| `website/src/tutorial-output/cpp/cov.txt` | 610 |
| `website/src/tutorial-output/cpp/crashes.txt` | 1018 |
| `website/src/tutorial-output/cpp/fuzz.txt` | 406 |
| `website/src/tutorial-output/cpp/load-1.txt` | 130 |
| `website/src/tutorial-output/cpp/probe-1.txt` | 288 |
| `website/src/tutorial-output/cpp/probe-2.txt` | 290 |
| `website/src/tutorial-output/cpp/repro.txt` | 445 |
| `website/src/tutorial-output/cpp/sample.txt` | 314 |
| `website/src/tutorial-output/cpp/trace-eq.txt` | 944 |
| `website/src/tutorial-output/cpp/trace-hash.txt` | 2608 |
| `website/src/tutorial-output/cpp/trace-tmp.txt` | 4781 |
| `website/src/tutorial-output/cpp/try-bad.txt` | 144 |
| `website/src/tutorial-output/cpp/try-min.txt` | 155 |
| `website/src/tutorial-output/cpp/write.txt` | 513 |
| `website/src/tutorial-output/cpp/written.txt` | 1213 |
| `website/src/tutorial-output/go/build.txt` | 248 |
| `website/src/tutorial-output/go/cov.txt` | 419 |
| `website/src/tutorial-output/go/crashes.txt` | 985 |
| `website/src/tutorial-output/go/fuzz.txt` | 405 |
| `website/src/tutorial-output/go/load-1.txt` | 183 |
| `website/src/tutorial-output/go/probe-1.txt` | 286 |
| `website/src/tutorial-output/go/probe-2.txt` | 287 |
| `website/src/tutorial-output/go/repro.txt` | 445 |
| `website/src/tutorial-output/go/sample.txt` | 779 |
| `website/src/tutorial-output/go/trace-eq.txt` | 1016 |
| `website/src/tutorial-output/go/trace-hash.txt` | 808 |
| `website/src/tutorial-output/go/trace-tmp.txt` | 1138 |
| `website/src/tutorial-output/go/try-bad.txt` | 153 |
| `website/src/tutorial-output/go/try-min.txt` | 164 |
| `website/src/tutorial-output/go/write.txt` | 522 |
| `website/src/tutorial-output/go/written.txt` | 473 |
| `website/src/tutorial-output/java/build.txt` | 248 |
| `website/src/tutorial-output/java/cov.txt` | 459 |
| `website/src/tutorial-output/java/crashes.txt` | 1130 |
| `website/src/tutorial-output/java/fuzz.txt` | 401 |
| `website/src/tutorial-output/java/load-1.txt` | 152 |
| `website/src/tutorial-output/java/probe-1.txt` | 565 |
| `website/src/tutorial-output/java/probe-2.txt` | 570 |
| `website/src/tutorial-output/java/repro.txt` | 445 |
| `website/src/tutorial-output/java/sample.txt` | 408 |
| `website/src/tutorial-output/java/trace-eq.txt` | 943 |
| `website/src/tutorial-output/java/trace-hash.txt` | 1340 |
| `website/src/tutorial-output/java/trace-tmp.txt` | 1128 |
| `website/src/tutorial-output/java/try-bad.txt` | 149 |
| `website/src/tutorial-output/java/try-min.txt` | 160 |
| `website/src/tutorial-output/java/write.txt` | 748 |
| `website/src/tutorial-output/java/written.txt` | 598 |
| `website/src/tutorial-output/javascript/build.txt` | 248 |
| `website/src/tutorial-output/javascript/cov.txt` | 523 |
| `website/src/tutorial-output/javascript/crashes.txt` | 1249 |
| `website/src/tutorial-output/javascript/fuzz.txt` | 400 |
| `website/src/tutorial-output/javascript/load-1.txt` | 135 |
| `website/src/tutorial-output/javascript/probe-1.txt` | 282 |
| `website/src/tutorial-output/javascript/probe-2.txt` | 283 |
| `website/src/tutorial-output/javascript/repro.txt` | 445 |
| `website/src/tutorial-output/javascript/sample.txt` | 402 |
| `website/src/tutorial-output/javascript/trace-eq.txt` | 949 |
| `website/src/tutorial-output/javascript/trace-hash.txt` | 1014 |
| `website/src/tutorial-output/javascript/trace-tmp.txt` | 1350 |
| `website/src/tutorial-output/javascript/try-bad.txt` | 142 |
| `website/src/tutorial-output/javascript/try-min.txt` | 153 |
| `website/src/tutorial-output/javascript/write.txt` | 711 |
| `website/src/tutorial-output/javascript/written.txt` | 480 |
| `website/src/tutorial-output/objc/build.txt` | 248 |
| `website/src/tutorial-output/objc/cov.txt` | 656 |
| `website/src/tutorial-output/objc/crashes.txt` | 1147 |
| `website/src/tutorial-output/objc/fuzz.txt` | 405 |
| `website/src/tutorial-output/objc/load-1.txt` | 131 |
| `website/src/tutorial-output/objc/probe-1.txt` | 285 |
| `website/src/tutorial-output/objc/probe-2.txt` | 575 |
| `website/src/tutorial-output/objc/repro.txt` | 445 |
| `website/src/tutorial-output/objc/sample.txt` | 308 |
| `website/src/tutorial-output/objc/trace-eq.txt` | 996 |
| `website/src/tutorial-output/objc/trace-hash.txt` | 3294 |
| `website/src/tutorial-output/objc/trace-tmp.txt` | 3726 |
| `website/src/tutorial-output/objc/try-bad.txt` | 155 |
| `website/src/tutorial-output/objc/try-min.txt` | 166 |
| `website/src/tutorial-output/objc/write.txt` | 525 |
| `website/src/tutorial-output/objc/written.txt` | 584 |
| `website/src/tutorial-output/python/build.txt` | 248 |
| `website/src/tutorial-output/python/cov.txt` | 640 |
| `website/src/tutorial-output/python/crashes.txt` | 1207 |
| `website/src/tutorial-output/python/fuzz.txt` | 401 |
| `website/src/tutorial-output/python/load-1.txt` | 138 |
| `website/src/tutorial-output/python/probe-1.txt` | 282 |
| `website/src/tutorial-output/python/probe-2.txt` | 283 |
| `website/src/tutorial-output/python/repro.txt` | 445 |
| `website/src/tutorial-output/python/sample.txt` | 282 |
| `website/src/tutorial-output/python/trace-eq.txt` | 947 |
| `website/src/tutorial-output/python/trace-hash.txt` | 885 |
| `website/src/tutorial-output/python/trace-tmp.txt` | 1266 |
| `website/src/tutorial-output/python/try-bad.txt` | 134 |
| `website/src/tutorial-output/python/try-min.txt` | 145 |
| `website/src/tutorial-output/python/write.txt` | 690 |
| `website/src/tutorial-output/python/written.txt` | 469 |
| `website/src/tutorial-output/ruby/build.txt` | 248 |
| `website/src/tutorial-output/ruby/cov.txt` | 627 |
| `website/src/tutorial-output/ruby/crashes.txt` | 1099 |
| `website/src/tutorial-output/ruby/fuzz.txt` | 400 |
| `website/src/tutorial-output/ruby/load-1.txt` | 140 |
| `website/src/tutorial-output/ruby/probe-1.txt` | 282 |
| `website/src/tutorial-output/ruby/probe-2.txt` | 574 |
| `website/src/tutorial-output/ruby/repro.txt` | 445 |
| `website/src/tutorial-output/ruby/sample.txt` | 296 |
| `website/src/tutorial-output/ruby/trace-eq.txt` | 1004 |
| `website/src/tutorial-output/ruby/trace-hash.txt` | 1198 |
| `website/src/tutorial-output/ruby/trace-tmp.txt` | 1657 |
| `website/src/tutorial-output/ruby/try-bad.txt` | 133 |
| `website/src/tutorial-output/ruby/try-min.txt` | 144 |
| `website/src/tutorial-output/ruby/write.txt` | 482 |
| `website/src/tutorial-output/ruby/written.txt` | 501 |
| `website/src/tutorial-output/rust/build.txt` | 248 |
| `website/src/tutorial-output/rust/cov.txt` | 588 |
| `website/src/tutorial-output/rust/crashes.txt` | 818 |
| `website/src/tutorial-output/rust/fuzz.txt` | 407 |
| `website/src/tutorial-output/rust/load-1.txt` | 179 |
| `website/src/tutorial-output/rust/probe-1.txt` | 289 |
| `website/src/tutorial-output/rust/probe-2.txt` | 571 |
| `website/src/tutorial-output/rust/repro.txt` | 445 |
| `website/src/tutorial-output/rust/sample.txt` | 497 |
| `website/src/tutorial-output/rust/trace-eq.txt` | 1046 |
| `website/src/tutorial-output/rust/trace-hash.txt` | 992 |
| `website/src/tutorial-output/rust/trace-tmp.txt` | 1302 |
| `website/src/tutorial-output/rust/try-bad.txt` | 188 |
| `website/src/tutorial-output/rust/try-min.txt` | 199 |
| `website/src/tutorial-output/rust/write.txt` | 848 |
| `website/src/tutorial-output/rust/written.txt` | 629 |
| `website/src/tutorial-output/swift/build.txt` | 277 |
| `website/src/tutorial-output/swift/cov.txt` | 985 |
| `website/src/tutorial-output/swift/crashes.txt` | 1191 |
| `website/src/tutorial-output/swift/fuzz.txt` | 407 |
| `website/src/tutorial-output/swift/load-1.txt` | 131 |
| `website/src/tutorial-output/swift/probe-1.txt` | 290 |
| `website/src/tutorial-output/swift/probe-2.txt` | 579 |
| `website/src/tutorial-output/swift/repro.txt` | 445 |
| `website/src/tutorial-output/swift/sample.txt` | 308 |
| `website/src/tutorial-output/swift/trace-eq.txt` | 925 |
| `website/src/tutorial-output/swift/trace-hash.txt` | 4041 |
| `website/src/tutorial-output/swift/trace-tmp.txt` | 4297 |
| `website/src/tutorial-output/swift/try-bad.txt` | 185 |
| `website/src/tutorial-output/swift/try-min.txt` | 196 |
| `website/src/tutorial-output/swift/write.txt` | 589 |
| `website/src/tutorial-output/swift/written.txt` | 521 |

## Removed — evaluation projects (`projects/`, 186 files, 1461011 B)

Decision D4 — minimize.phext `1.1.1/1.3.1/1.1.4`

(1) Path-form check: for each of the 24 project roots, the string 'projects/<lang>/<name>' occurs nowhere outside that project's own tree in the post-pass-1 tree; the only 'projects/' string in the whole kept tree is README.md:20, a link to the class index projects/README.md itself (the index is part of this class and is cut with it; the README link becomes dangling — upstream docs are not rewritten, the drift is recorded here and in PATCHES.md, same treatment as F2). The one apparent exception, projects/README.md's 'cd projects/python/tomlkit', is inside the class. (2) Name-form check: the only name hits outside projects/ are (a) skill/stitch/reference worked examples of the `stitch init` command naming the upstream libraries with git URLs — cpp.md: 'stitch init cjson --git https://github.com/DaveGamble/cJSON --rev v1.7.18'; python.md (tomlkit), ruby.md (rexml), swift.md (swiftsoup) likewise; rust.md's 'stitch init semver' names dtolnay/semver, a different library than javascript/semver — instructions for creating a new project, not references to these checked-in trees; (b) identifier collisions (expr, yaml, url, regex as ordinary code identifiers) and engine/Cargo.lock crate names (semver, smallvec — the Rust engine's own dependencies). (3) tests/standalone_fidelity.py takes PROJECT_DIR arguments and names no project; tests/languages.py and tests/smoke.sh operate on examples/, never projects/. (4) projects/ appears in neither the wheel force-include table nor the sdist include list in pyproject.toml — it ships in no artifact.

| File | Bytes |
|---|---:|
| `projects/README.md` | 5032 |
| `projects/cpp/cjson/.dockerignore` | 13 |
| `projects/cpp/cjson/.gitignore` | 9 |
| `projects/cpp/cjson/Dockerfile` | 308 |
| `projects/cpp/cjson/harness/build/create.cpp` | 3245 |
| `projects/cpp/cjson/harness/objects.hpp` | 5430 |
| `projects/cpp/cjson/harness/parse/parse.cpp` | 1817 |
| `projects/cpp/cjson/harness/query/print.cpp` | 1197 |
| `projects/cpp/cjson/harness/query/query.cpp` | 5722 |
| `projects/cpp/cjson/harness/tree/array.cpp` | 2297 |
| `projects/cpp/cjson/harness/tree/object.cpp` | 4093 |
| `projects/cpp/cjson/harness/tree/references.cpp` | 4146 |
| `projects/cpp/cjson/harness/utils/utils.cpp` | 4154 |
| `projects/cpp/cjson/stitch.toml` | 739 |
| `projects/cpp/libxml2/.dockerignore` | 8 |
| `projects/cpp/libxml2/.gitignore` | 9 |
| `projects/cpp/libxml2/Dockerfile` | 556 |
| `projects/cpp/libxml2/harness/ext/containers.cpp` | 6102 |
| `projects/cpp/libxml2/harness/ext/g_axes.cpp` | 30867 |
| `projects/cpp/libxml2/harness/ext/g_more.cpp` | 14746 |
| `projects/cpp/libxml2/harness/ext/g_options.cpp` | 65040 |
| `projects/cpp/libxml2/harness/ext/g_regex.cpp` | 3031 |
| `projects/cpp/libxml2/harness/ext/io_save.cpp` | 19625 |
| `projects/cpp/libxml2/harness/ext/parsers.cpp` | 12005 |
| `projects/cpp/libxml2/harness/ext/reader.cpp` | 18336 |
| `projects/cpp/libxml2/harness/ext/reader2.cpp` | 14977 |
| `projects/cpp/libxml2/harness/ext/schema2.cpp` | 16622 |
| `projects/cpp/libxml2/harness/ext/schemas.cpp` | 7176 |
| `projects/cpp/libxml2/harness/ext/strings.cpp` | 8094 |
| `projects/cpp/libxml2/harness/ext/tree2.cpp` | 11812 |
| `projects/cpp/libxml2/harness/ext/uris.cpp` | 3008 |
| `projects/cpp/libxml2/harness/ext/writer.cpp` | 4680 |
| `projects/cpp/libxml2/harness/ext/writer2.cpp` | 15036 |
| `projects/cpp/libxml2/harness/ext/xpathfn.cpp` | 11583 |
| `projects/cpp/libxml2/harness/ext/xsd.hpp` | 1835 |
| `projects/cpp/libxml2/harness/misc/api2.cpp` | 19959 |
| `projects/cpp/libxml2/harness/misc/misc.cpp` | 3010 |
| `projects/cpp/libxml2/harness/objects.hpp` | 11610 |
| `projects/cpp/libxml2/harness/parse/parse.cpp` | 2851 |
| `projects/cpp/libxml2/harness/parse/parse2.cpp` | 22068 |
| `projects/cpp/libxml2/harness/parse/sax2.cpp` | 7353 |
| `projects/cpp/libxml2/harness/query/xpath.cpp` | 1606 |
| `projects/cpp/libxml2/harness/tree/build.cpp` | 15449 |
| `projects/cpp/libxml2/harness/tree/tree.cpp` | 6596 |
| `projects/cpp/libxml2/harness/xpath/eval.cpp` | 5481 |
| `projects/cpp/libxml2/harness/xpath/nodesets.cpp` | 19097 |
| `projects/cpp/libxml2/harness/xpath/values.cpp` | 13410 |
| `projects/cpp/libxml2/stitch.toml` | 728 |
| `projects/cpp/tinyxml2/.dockerignore` | 8 |
| `projects/cpp/tinyxml2/.gitignore` | 9 |
| `projects/cpp/tinyxml2/Dockerfile` | 820 |
| `projects/cpp/tinyxml2/harness/attr/attr.cpp` | 6500 |
| `projects/cpp/tinyxml2/harness/attr/text.cpp` | 5601 |
| `projects/cpp/tinyxml2/harness/attr/values.cpp` | 5103 |
| `projects/cpp/tinyxml2/harness/check/consistency.cpp` | 2784 |
| `projects/cpp/tinyxml2/harness/doc/copy.cpp` | 4400 |
| `projects/cpp/tinyxml2/harness/doc/decoders.cpp` | 2479 |
| `projects/cpp/tinyxml2/harness/doc/doc.cpp` | 2204 |
| `projects/cpp/tinyxml2/harness/objects.hpp` | 2640 |
| `projects/cpp/tinyxml2/harness/print/print.cpp` | 14785 |
| `projects/cpp/tinyxml2/harness/tree/create.cpp` | 1233 |
| `projects/cpp/tinyxml2/harness/tree/handle.cpp` | 2782 |
| `projects/cpp/tinyxml2/harness/tree/insert.cpp` | 4334 |
| `projects/cpp/tinyxml2/harness/tree/insert_new.cpp` | 3823 |
| `projects/cpp/tinyxml2/harness/tree/nav.cpp` | 3083 |
| `projects/cpp/tinyxml2/harness/util/util.cpp` | 6404 |
| `projects/cpp/tinyxml2/stitch.toml` | 675 |
| `projects/go/expr/.dockerignore` | 8 |
| `projects/go/expr/.gitignore` | 9 |
| `projects/go/expr/Dockerfile` | 277 |
| `projects/go/expr/harness/api.go` | 12911 |
| `projects/go/expr/harness/stubs.go` | 15235 |
| `projects/go/expr/stitch.toml` | 609 |
| `projects/go/gjson/.dockerignore` | 8 |
| `projects/go/gjson/.gitignore` | 9 |
| `projects/go/gjson/Dockerfile` | 93 |
| `projects/go/gjson/harness/stubs.go` | 11310 |
| `projects/go/gjson/stitch.toml` | 365 |
| `projects/go/yaml/.dockerignore` | 8 |
| `projects/go/yaml/.gitignore` | 9 |
| `projects/go/yaml/Dockerfile` | 93 |
| `projects/go/yaml/harness/options.go` | 9498 |
| `projects/go/yaml/harness/stubs.go` | 17467 |
| `projects/go/yaml/stitch.toml` | 447 |
| `projects/java/commons-compress/.dockerignore` | 8 |
| `projects/java/commons-compress/.gitignore` | 9 |
| `projects/java/commons-compress/Dockerfile` | 1351 |
| `projects/java/commons-compress/harness/Api.java` | 105372 |
| `projects/java/commons-compress/harness/Stubs.java` | 21338 |
| `projects/java/commons-compress/stitch.toml` | 715 |
| `projects/java/jsoup/.dockerignore` | 8 |
| `projects/java/jsoup/.gitignore` | 9 |
| `projects/java/jsoup/Dockerfile` | 412 |
| `projects/java/jsoup/harness/Stubs.java` | 66121 |
| `projects/java/jsoup/stitch.toml` | 322 |
| `projects/java/snakeyaml/.dockerignore` | 8 |
| `projects/java/snakeyaml/.gitignore` | 9 |
| `projects/java/snakeyaml/Dockerfile` | 504 |
| `projects/java/snakeyaml/harness/Api.java` | 53391 |
| `projects/java/snakeyaml/harness/Stubs.java` | 36423 |
| `projects/java/snakeyaml/stitch.toml` | 552 |
| `projects/javascript/handlebars/.dockerignore` | 8 |
| `projects/javascript/handlebars/.gitignore` | 9 |
| `projects/javascript/handlebars/Dockerfile` | 363 |
| `projects/javascript/handlebars/harness/stubs.js` | 22858 |
| `projects/javascript/handlebars/stitch.toml` | 509 |
| `projects/javascript/lodash/.dockerignore` | 8 |
| `projects/javascript/lodash/.gitignore` | 9 |
| `projects/javascript/lodash/Dockerfile` | 132 |
| `projects/javascript/lodash/harness/arrays.js` | 19908 |
| `projects/javascript/lodash/harness/chain.js` | 5719 |
| `projects/javascript/lodash/harness/common.js` | 5646 |
| `projects/javascript/lodash/harness/func.js` | 13439 |
| `projects/javascript/lodash/harness/lang.js` | 7488 |
| `projects/javascript/lodash/harness/strings.js` | 10508 |
| `projects/javascript/lodash/harness/stubs.js` | 13311 |
| `projects/javascript/lodash/stitch.toml` | 280 |
| `projects/javascript/semver/.dockerignore` | 8 |
| `projects/javascript/semver/.gitignore` | 9 |
| `projects/javascript/semver/Dockerfile` | 207 |
| `projects/javascript/semver/harness/stubs.js` | 17017 |
| `projects/javascript/semver/stitch.toml` | 260 |
| `projects/python/dateutil/.dockerignore` | 8 |
| `projects/python/dateutil/.gitignore` | 9 |
| `projects/python/dateutil/Dockerfile` | 228 |
| `projects/python/dateutil/harness/stubs.py` | 34293 |
| `projects/python/dateutil/stitch.toml` | 275 |
| `projects/python/jinja2/.dockerignore` | 8 |
| `projects/python/jinja2/.gitignore` | 9 |
| `projects/python/jinja2/Dockerfile` | 313 |
| `projects/python/jinja2/harness/stubs.py` | 39537 |
| `projects/python/jinja2/stitch.toml` | 494 |
| `projects/python/tomlkit/.dockerignore` | 8 |
| `projects/python/tomlkit/.gitignore` | 9 |
| `projects/python/tomlkit/Dockerfile` | 98 |
| `projects/python/tomlkit/harness/stubs.py` | 34811 |
| `projects/python/tomlkit/stitch.toml` | 271 |
| `projects/ruby/addressable/.dockerignore` | 8 |
| `projects/ruby/addressable/.gitignore` | 9 |
| `projects/ruby/addressable/Dockerfile` | 296 |
| `projects/ruby/addressable/harness/stubs.rb` | 22333 |
| `projects/ruby/addressable/stitch.toml` | 473 |
| `projects/ruby/mail/.dockerignore` | 8 |
| `projects/ruby/mail/.gitignore` | 9 |
| `projects/ruby/mail/Dockerfile` | 299 |
| `projects/ruby/mail/harness/stubs.rb` | 32650 |
| `projects/ruby/mail/stitch.toml` | 443 |
| `projects/ruby/rexml/.dockerignore` | 8 |
| `projects/ruby/rexml/.gitignore` | 9 |
| `projects/ruby/rexml/Dockerfile` | 192 |
| `projects/ruby/rexml/harness/stubs.rb` | 40366 |
| `projects/ruby/rexml/stitch.toml` | 445 |
| `projects/rust/regex/.dockerignore` | 8 |
| `projects/rust/regex/.gitignore` | 9 |
| `projects/rust/regex/Dockerfile` | 304 |
| `projects/rust/regex/harness/automata.rs` | 49360 |
| `projects/rust/regex/harness/objects.rs` | 4107 |
| `projects/rust/regex/harness/stubs.rs` | 16642 |
| `projects/rust/regex/harness/syntax.rs` | 21475 |
| `projects/rust/regex/stitch.toml` | 561 |
| `projects/rust/smallvec/.dockerignore` | 8 |
| `projects/rust/smallvec/.gitignore` | 9 |
| `projects/rust/smallvec/Dockerfile` | 62 |
| `projects/rust/smallvec/harness/stubs.rs` | 26813 |
| `projects/rust/smallvec/stitch.toml` | 593 |
| `projects/rust/url/.dockerignore` | 8 |
| `projects/rust/url/.gitignore` | 9 |
| `projects/rust/url/Dockerfile` | 62 |
| `projects/rust/url/harness/stubs.rs` | 20266 |
| `projects/rust/url/stitch.toml` | 275 |
| `projects/swift/swift-syntax/.dockerignore` | 8 |
| `projects/swift/swift-syntax/.gitignore` | 9 |
| `projects/swift/swift-syntax/Dockerfile` | 286 |
| `projects/swift/swift-syntax/harness/diagnostic_messages.swift` | 7887 |
| `projects/swift/swift-syntax/harness/stubs.swift` | 48155 |
| `projects/swift/swift-syntax/stitch.toml` | 1252 |
| `projects/swift/swiftsoup/.dockerignore` | 8 |
| `projects/swift/swiftsoup/.gitignore` | 9 |
| `projects/swift/swiftsoup/Dockerfile` | 286 |
| `projects/swift/swiftsoup/harness/stubs.swift` | 46591 |
| `projects/swift/swiftsoup/stitch.toml` | 591 |
| `projects/swift/yams/.dockerignore` | 8 |
| `projects/swift/yams/.gitignore` | 9 |
| `projects/swift/yams/Dockerfile` | 286 |
| `projects/swift/yams/harness/stubs.swift` | 31715 |
| `projects/swift/yams/stitch.toml` | 582 |

## Removed — unreferenced example (`examples/cpp-demo`, 7 files, 6696 B)

Decision D5 — minimize.phext `1.1.1/1.3.1/1.1.5`

tests/smoke.sh — the C/C++ end-to-end flow — runs on examples/demolib, not cpp-demo. tests/languages.py builds its demo path as examples/<lang>-demo for DEMOS keys python, javascript, java, go, rust, ruby, swift, objc; there is no cpp key. languages/README.md:127 states the convention: an example in examples/<lang>-demo 'and a line in tests/languages.py' — cpp-demo has no such line. The literal string 'cpp-demo' occurs nowhere in the in-scope tree outside examples/cpp-demo/stitch.toml's own name field. Every other demo root is referenced (demolib + demolib-src.bundle by smoke.sh; the eight <lang>-demo trees by languages.py construction) and stays.

| File | Bytes |
|---|---:|
| `examples/cpp-demo/.dockerignore` | 8 |
| `examples/cpp-demo/Dockerfile` | 101 |
| `examples/cpp-demo/harness/stubs.cpp` | 1915 |
| `examples/cpp-demo/lib/Makefile` | 63 |
| `examples/cpp-demo/lib/kv.c` | 3653 |
| `examples/cpp-demo/lib/kv.h` | 798 |
| `examples/cpp-demo/stitch.toml` | 158 |

## Modified — ignore files lose their `website/` lines (D7)

Decision D7 — minimize.phext `1.1.1/1.3.1/1.1.7`

after D2, .gitignore's '# docs site' block (website/node_modules/, website/dist/, website/.astro/, website/src/content/docs/reference/languages/, website/src/content/docs/reference/cli.md, website/src/content/docs/reference/stitch-toml.md, website/src/content/docs/agents/) and .dockerignore's 'website' line name a tree that no longer exists. Those exact lines are removed; no other line of either file changes. (.dockerignore's 'docs' entry also names no current path but is outside F4's scope and is left alone.)

Lines removed:
.gitignore: # docs site
.gitignore: website/node_modules/
.gitignore: website/dist/
.gitignore: website/.astro/
.gitignore: website/src/content/docs/reference/languages/
.gitignore: website/src/content/docs/reference/cli.md
.gitignore: website/src/content/docs/reference/stitch-toml.md
.gitignore: website/src/content/docs/agents/
.dockerignore: website

## Sweeps with no further removals

Decision D3 — minimize.phext `1.1.1/1.3.1/1.1.3` (pass 1, class 3) and decision D7 (pass 2, class 5: duplicate-hash, generated-file, and languages/ sweeps) found nothing further that qualifies; D7's evidence is recorded in the phext. Decision D6 — minimize.phext `1.1.1/1.3.1/1.1.6`: `cli/stitch_fuzz/lints.py` was investigated for removal and is **kept** — it is imported and called by the CLI (see F6). The minimization is exactly the 413 files above (2189361 B) plus the two ignore-file line removals.

## Findings recorded, not patched

From minimize.phext ch.4 — kept files with known issues, and one held decision, for the record:

- F1 — F1 — cli/stitch_fuzz/lints.py (7,224 B): no static reference
- F2 — F2 — Docs describe the GitHub Actions flow that D1 removes
- F3 — F3 — The CLI pulls container images that images.yml publishes
- F4 — F4 — Ignore rules mention website/ after D2
- F5 — F5 — HELD CUT, measured not executed: whole language backends (pass 2)
- F6 — F6 — F1 WITHDRAWN: cli/stitch_fuzz/lints.py is referenced and live
