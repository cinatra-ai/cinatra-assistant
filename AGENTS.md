# cinatra-assistant — AGENTS.md

Read this guidance for `@cinatra-ai/cinatra-assistant` alongside the shared
Cinatra extension conventions.

## Package

This `agent` extension declares the built-in **Cinatra** assistant. Its role
`default-assistant` in `package.json` marks the assistant that core uses when a
chat names no other one, so that core needs no package name for it.

The `assistant` block in the package-root `cinatra/config.json` is the entire
payload. An assistant declaration and a compilable `cinatra/oas.json` flow are
mutually exclusive.

## Declaration rules

The manifest generator, install validation, production store read, and
connector-access-config scan share the `assistant-declaration` parser.

- `formatVersion` and `abiVersion` must both equal `1`.
- The parser rejects unknown keys at every level.
- `preferredTag` must already be normalized. Use lowercase letters and digits
  with single `_` or `-` separators. Cinatra's preferred tag is `cinatra`.
  An administrator can change the tag. All assistant tags are lowercase.
- `launch` and `delivery` are required. Cinatra uses `local` launch and
  `host-runtime` delivery.
- The declaration must project to a valid `assistant_config` sidecar with
  `persona` and `skillBundle`.

## Skill bundle and dependencies

Keep the four routers in `skillBundle` in the same order as core's
`CINATRA_ASSISTANT_SKILL_BUNDLE`. The first entry, `chat-assistant-core`, is
the always-loaded system skill.

`package.json#cinatra.dependencies` lists four required runtime dependencies,
one skill package per router in bundle order. Each package provides a router
in `SKILL.md` and supporting guidance in `references/*.md` that the router
reads on demand.

Keep the bundle at 4 slugs, with a maximum of 7. The 4 slugs plus the personal
delta make 5 resolved skills. The limit of 8 includes the personal delta.

## Model access and credentials

The workspace's default provider answers requests. This package names no
provider and requires no connector. Keep keys, tokens, and other secrets out
of this repository.

## Identity carry-over

Until core requires this package, core seeds the assistant from its own copy of
these values and does not read the role. Update both copies together.

## Validation

CI runs the application's extension conformance checker and the organization's
hygiene checks.
