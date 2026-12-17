# Account egress nodes

A host-capability plugin manifest for CliWeave. It enables the built-in account
node registry and account-to-node bindings; it does not ship executable code.

## Install

Install the catalog entry in a CliWeave instance, review it, and enable it:

```sh
cliweave plugin install egress-nodes
cliweave plugin enable egress-nodes
cliweave plugin run egress-nodes
```

The host owns subscription parsing, node storage, and proxy-process handling.
Disabling this plugin stops management operations but does not silently remove
existing account bindings.

## Safety boundary

- The manifest contains no Python, shell, HTML, URL, or native command.
- No credentials, account list, subscription URL, or proxy configuration is
  included in this repository.
- The host validates HTTPS subscription input and exposes only sanitized node
  identifiers and names through its management API.
- This plugin does not authenticate accounts or execute model requests.

## Verification

Validate the manifest with the host loader before enabling it:

```sh
cliweave plugin validate plugin.json
```

The plugin is MIT-licensed. The host's capability implementation and its
security policy remain the source of truth.
