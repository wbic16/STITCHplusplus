# PATCHES.md — how this fork diverges from upstream

Fork: `wbic16/STITCHplusplus` of `hgarrereyn/STITCHplusplus`
Fork base: `945ef8b1d50fd6c8d90932849c05e71ee006f27e` (upstream `main` at fork time, 2026-11-27)
Change set: minimization, EE 1198 (2026-11-27) — task `34.6.5/7.6.8/6.5.11`
Working record: `minimize.phext` (SQ-hosted on aletheia-core, `~/work/stitchplusplus-minimize/`) — this file is rendered from it.

Upstream authorship and attribution are unchanged: README, the paper citation, and LICENSE (MIT) stand exactly as upstream published them. Nothing in this patch set modifies any upstream file's contents; it only removes the two classes below.

## Scope note — seed data untouched

Per Will's direction (2026-11-27): the SEED-DATA category — 3,593 files of fuzzing seed corpora, principally under `projects/*/harness/data/`, plus seed files under `examples/` — is out of scope for the minimization review and is **untouched** by this patch set: no seed file is added, modified, or deleted. A post-cut manifest diff against the EE 1197 categorization verifies this (seed section identical).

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

## Class 3 — no further removals

Decision D3 — minimize.phext `1.1.1/1.3.1/1.1.3`: the remaining in-scope files were individually checked for unreferenced bulk (path scan, duplicate scan, largest-file review, code-level reference greps). None qualified. The minimization is exactly the 220 files above (721654 B).

## Findings recorded, not patched

From minimize.phext ch.4 — kept files with known issues, for the record:

- F1 — F1 — cli/stitch_fuzz/lints.py (7,224 B): no static reference
- F2 — F2 — Docs describe the GitHub Actions flow that D1 removes
- F3 — F3 — The CLI pulls container images that images.yml publishes
- F4 — F4 — Ignore rules mention website/ after D2
