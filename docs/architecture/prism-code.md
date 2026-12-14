# Prism Code (dataflow-policy) architecture

Observed source boundaries at `9c06a9f3ad7099daa8141d247abdc60d784f0733`.

| Boundary | Canonical sources |
| --- | --- |
| Model | [src/Specification.lex.tex](../../src/Specification.lex.tex), [src/System.lex.tex](../../src/System.lex.tex), [src/Engine.lex.tex](../../src/Engine.lex.tex) |
| Architecture | [src/Architecture.lex.tex](../../src/Architecture.lex.tex), [src/Security.lex.tex](../../src/Security.lex.tex) |
| Compiler identity | [lexlean.toml](../../lexlean.toml), [lexlean.lock](../../lexlean.lock), [prismpm.lock](../../prismpm.lock) |
| Claims | [model](../../model), [features](../../features), [crates/conformance](../../crates/conformance) |
| Publication | [.github/workflows/publish-pages.yml](../../.github/workflows/publish-pages.yml), [.github/workflows/release.yml](../../.github/workflows/release.yml) |
| Native acceptance | [Justfile](../../Justfile), [bootstrap](../../.github/workflows/bootstrap.yml), [VERIFICATION.md](../../VERIFICATION.md) |

Distinguish the dataflow-policy application from the prism-code npm SDK, modeled policy decisions from actual host privacy enforcement, and native build from publication. Generated claims remain source-owned. Accountable owner is NOT_ESTABLISHED; this map grants no release, publication or policy exception.
