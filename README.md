# Cinatra

The built-in Cinatra conversational assistant.

This `agent` extension declares the role `default-assistant` in `package.json`.
The role marks the assistant that core uses when a chat names no other one.

## How Cinatra runs

The assistant appears as **Cinatra**. Its preferred tag is `cinatra`. An
administrator can change the tag. All assistant tags are lowercase.

Cinatra launches locally (`local`) and handles turns in the host process
(`host-runtime`). The workspace's default provider answers requests. This
package names no provider, requires no connector, and handles no credentials.
Platform policy governs which tools and agents Cinatra can use.

## Skills

Cinatra requires four skill packages at runtime. Their order in
`cinatra.dependencies` matches the four routers in `skillBundle`.

1. `chat-assistant-core` is the always-loaded system skill.
2. `chat-automation-authoring` guides automation authoring.
3. `company-research` guides company research.
4. `blog-content` guides blog writing.

## Configuration

The `assistant` block in `cinatra/config.json` declares the assistant. At
install time, the shared parser requires `formatVersion` and `abiVersion` to
equal `1` and rejects unknown keys.

Until core requires this package, core seeds the assistant from its own copy of
these values and does not read the role. Both copies change together.
