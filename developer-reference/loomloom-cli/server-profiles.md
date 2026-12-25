---
title: "Server Profiles"
description: "Register, inspect, switch, and remove verified LoomCog Server profiles."
icon: "server"
---

LoomCog `v0.2.1` stores verified Server profiles locally so one CLI installation can work with ShengSuanYun, CogFoundry, or a compatible custom Server without mixing credentials.

## Register a Server

A profile is created only after `doctor` verifies the exact Server and Token:

```bash
loomcog doctor \
  --server "<exact-server-url>" \
  --token "<matching-api-token>" \
  --output json
```

You may add `--name <profile-name>` to choose a lowercase profile name. Otherwise, the CLI generates one. A successful result returns:

- `profile`: saved profile name;
- `server`: normalized Server URL;
- `platform`: `shengsuanyun`, `cogfoundry`, or `custom`;
- `token_env`: profile-specific Token environment variable;
- `next_action`: whether the Token still needs to be persisted.

If verification fails, LoomCog does not save or activate the new Server.

## List profiles

```bash
loomcog server list
loomcog server list --output json
```

The output identifies the active profile and whether a credential is available without printing the Token.

## Switch the active profile

```bash
loomcog server use <name-or-server>
loomcog doctor --output json
```

Switch only when you intend to change environments. The active profile determines the default Server and the profile-specific Token variable used by authenticated commands.

## Remove a profile

```bash
loomcog server remove <name-or-server>
```

Removing a profile deletes its local profile metadata and any browser credential saved by `loomcog login`. It does not remove the corresponding API Token from shell profiles or user-level environment settings. The command reports the exact environment-variable name that may require separate cleanup.

<Warning>
  Never try one Token against multiple Servers. A Token must be sent only over HTTPS and only to the Server that issued it.
</Warning>
