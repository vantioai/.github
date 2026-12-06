Fixes VAN-___

<!--
First line: `Fixes VAN-123` closes the Linear issue when this merges.
Use `Refs VAN-123` instead to link the issue without closing it.

Branch name: use the Linear issue's branch name ("Copy git branch name"),
for example `engineering/van-123-short-title`.
-->

## What changed

<!-- What does this PR change, and why? -->

## Repo / surface

- [ ] `vantio-open-core` (Optics open-core)
- [ ] `vantio-optics-cursor-plugin` (observe-only)
- [ ] Other (explain)

## Checklist

- [ ] Change stays in Ring-3 / public Optics scope (no eBPF, no private PE imports)
- [ ] No secrets, customer data, prompts, or completions in the diff
- [ ] Tests or manual verification notes included when behavior changes
- [ ] Docs / version pins updated if user-facing

## Checks

<!-- One row per command you ran, with its return code. -->

| Command | Return code |
| --- | ---: |
| | |

## Base and head SHAs

- Base:
- Head:

## Gap list

<!-- What these checks do not prove. -->

-

## Review notes

Maintainers review best-effort. There is no merge promise. Do not merge without required council/review when your change touches release, publish, or containment paths.
