# AGENTS.md

This file provides guidance to AI coding agents (Claude Code, Codex, Cursor, GitHub Copilot) when working with code in this repository.

## Overview

Collection of production-ready MikroTik RouterOS configuration scripts (`.rsc`) for Layer 7 content filtering and multi-WAN load balancing. No build system or package manager -- all scripts are standalone files interpreted by the RouterOS CLI.

## Validation

No automated linting or tests. Validate scripts manually on a RouterOS device or [CHR](https://mikrotik.com/download) VM:

```sh
scp my-script.rsc admin@<router-ip>:/
ssh admin@<router-ip>
/import file-name=my-script.rsc
```

Verify with: `/ip firewall filter print`, `/ip firewall mangle print`, `/ip route print`, `/ip firewall nat print`.

## Architecture

**Layer 7 Filter configs** (`Layer7 Filter/`): single-WAN with segmented LAN. `ether1` = WAN, `ether2` = open (unrestricted) output, `ether3-5` bridged as protected output. Firewall chain order matters: accept whitelisted destinations, reject HTTPS (443), reject push notifications (2195), reject Layer 7 matches, reject all remaining -- all with ICMP network-unreachable.

**Load Balancer configs** (`LoadBalancer/`): dual-WAN PCC-based load balancing. `AUTO-BALANCE.rsc` auto-discovers PPPoE and DHCP WAN interfaces, cleans up previous rules, and rebuilds mangle/route/NAT entries using `both-addresses` as the PCC classifier. Cleanup finds earlier rules by comment, so re-runs stay idempotent only while the add and remove commands use the same tags: `Mascara<link>` for NAT, `Balance<link>` for mangle and routes, routing mark `rota<link>`. `RB750Gr3.rsc` is a complete device config that embeds a translated variant of the auto-balance script tagging NAT `Mask<link>` and routing marks `Route<link>`; both share the `Balance<link>` mangle/route comment, so either script replaces the other's mangle rules and routes but leaves the other's NAT masquerade rules behind.

## Conventions

- Firewall rules are order-dependent: whitelist first, specific blocks next, reject-all last.
- Device-specific configs: `<DeviceModel>.rsc` or `<DeviceModel>v<N>.rsc` for revisions.
- Automation scripts: ALL-CAPS naming (e.g., `AUTO-BALANCE.rsc`).
- Layer 7 configs go in `Layer7 Filter/`, load balancing configs in `LoadBalancer/`.

## CI

Every workflow in `.github/workflows/` calls a reusable definition in `rios0rios0/pipelines`, so CI behavior is defined there, not here. The pull-request gate (`checks.yaml`, shared `quality:basic-checks`) checks rebase status and the changelog-fragment rule below; every push to `main` creates a release (`release.yaml`).

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md) for prerequisites, workflow, and commit conventions.

<!-- chlog:start -->
## Changelog (chlog) — MANDATORY

If the repository you are working in uses chlog (a `.chlog.yaml` or `.chlog.yml`
config file, or a `.changes/` directory, exists at the project root), the
following is binding and ALWAYS applies: whenever you make ANY change, you MUST
create a changelog fragment as part of the same change — automatically, without
being asked, before committing.

- Do NOT edit CHANGELOG.md directly; it is generated from fragments.
- Create the fragment with:
  `chlog new --kind <Kind> --body '<past-tense description>'`
- Write an apostrophe inside the single-quoted body as `'\''`.
- Valid kinds: Added, Changed, Deprecated, Removed, Fixed, Security
- Choose the kind that best matches the change (e.g., new feature → Added,
  bug fix → Fixed, behavior change → Changed, removal → Removed, security fix → Security).
- If the change is backward-INCOMPATIBLE with the public API (a breaking
  change), you MUST add the `--breaking` flag:
  `chlog new --kind <Kind> --breaking --body '<past-tense description>'`.
  This is the ONLY thing that triggers a major version bump — the kind alone
  never does (per SemVer, major = incompatible change). When unsure whether a
  change breaks compatibility, ask the user instead of guessing.
- Fragments are YAML files in `.changes/unreleased/`; stage them with your commit.
- `chlog check` fails the build when a fragment is missing — never skip it.
<!-- chlog:end -->
