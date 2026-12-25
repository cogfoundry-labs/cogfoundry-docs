---
title: "Market for Creators"
description: "Publish and manage private-template versions as LoomCog SkillBots."
icon: "badge-dollar-sign"
---

Publishing creates an immutable Listing Version snapshot from one private-template version. Later private-template changes do not alter the live SkillBot automatically.

The selected private-template version must have at least one successful run before publication. New publication also enforces [TS-TOPOLOGY-001](/developer-reference/loomloom-cli/private-templates): newly authored or published versions cannot use expanded execution.

## Submit for review

Describe the intended Listing, version, display name, and price, then obtain explicit confirmation before running:

```bash
loomcog listing publish <template-id> \
  --template-version-id <version-id> \
  --display-name "My SkillBot" \
  --description "What this SkillBot does" \
  --task-fixed-fee 0.5
```

`--task-fixed-fee` uses normal decimal currency units. Preserve the returned `reviewRequestId`.

## Publish a change

Use the same publish command with `--listing-id <listing-id>`:

- To change only price, submit the currently published private-template version with the new fee.
- To change execution behavior, submit the new private-template version.

The active Listing Version remains unchanged until the review is approved.

## Inspect and manage Listings

```bash
loomcog listing list
loomcog listing show <listing-id>
loomcog listing versions <listing-id>
loomcog listing update <listing-id> --description "Updated description"
loomcog listing unlist <listing-id>
loomcog listing relist <listing-id>
loomcog listing withdraw <listing-id> --reason "Reason"
```

`listing update` submits public profile changes for review; it does not change pricing or the execution version. `unlist` stops new calls, while `relist` resumes them when allowed.

Track review requests directly:

```bash
loomcog creator review list
loomcog creator review get <review-request-id>
loomcog creator review withdraw <review-request-id> --reason "Reason"
```

<Warning>
  Publishing, price or version changes, profile updates, unlisting, relisting, and review withdrawal all change persistent remote state. An agent must explain the exact change and obtain explicit confirmation before each command.
</Warning>

See [Usage and earnings](/developer-reference/loomloom-cli/usage-and-earnings) for creator financial records.
