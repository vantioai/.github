# VAN-704: org profile says Phantom Engine is Roadmap, with one lab result

Wording change only. Base: `afc13b537a4c5a6407d57d15d0242da2ff6626d7` (main). File: `profile/README.md`. This file is public on github.com/vantioai once merged.

## Commands (run 2026-12-13, this checkout)

| Command | Return code | Result |
| --- | --- | --- |
| `bash scripts/check-org-agent-docs.sh` | 0 | `issue-templates-yaml-ok`, `org-agent-docs-ok` |
| `git grep -nE 'Observe \+ Enforce \+ Control\|delivers runtime protection' -- profile/README.md` | 1 | no match |

## Scope of the claim

The only enforcement result in this wording is Zach's owner sign-off on VAN-557 (comment `a54dc7e6`, 2026-12-12): "live_enforcement: PROVEN for these four rows only". Rows: ubuntu-2604 (`7.0.0-1021-gcp`), kernel-68 (`6.8.0-31-generic`), kernel-612 (`6.12.107+deb13-amd64`), debian-13 (`6.12.121+deb13-cloud-amd64`); build `63dccacb`; GCE e2-standard-4. Record: `vantio-phantom-engine` `evidence/step6-gce-20261211/OWNER-PROOF.md`. Enforcement for customers stays Roadmap: an enforcing start accepts lab keys only (`vantio-loader/src/signed_policy.rs`, `lab-nonprod`; VAN-97).

## Claims check

An independent adversarial claims check (a fresh agent given only the diffs and the evidence paths) confirmed each factual element against the bundles (sha256 of all four bundles checked) and raised 15 findings. Fixed in this change: wrong date (runs were 11 to 12 December; sign-off 12 December), "reviewed the run records" (the founder signed off; the review was a fresh reviewer and a Copilot read), an absolute "cannot talk its way past" sentence, missing exclusions (child processes, non-root users, machine type), "Present" status rows next to the new Roadmap row, present-tense Enterprise lines, and present-tense Phantom Engine lines in the generated open-core `llms-full.txt` sources. Logged, not fixed here: Optics manual pages (VAN-601), inconsistent product links (`/phantom` vs `/phantom-engine`, `vantio-open-core` vs `vantio-optics`). This check is not a council review and carries no verdict.

## Approval state

Zach said on 2026-12-13 that he signs off for Kate on the public wording and said go. The exact final words still go to him before any merge. Nothing is merged, published or deployed by this change.

## Gaps

- No CI run here. The profile links Optics to `vantioai/vantio-open-core`, which is a private repository today; that link is unchanged and logged on VAN-704.
