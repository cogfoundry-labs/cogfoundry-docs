---
title: "LoomCog workflows"
description: "Follow the supported end-to-end paths for official templates, reusable AI work IR, and SkillBots."
icon: "route"
---

LoomCog supports five primary workflows. Each one uses the active verified Server profile and preserves the separation between preparation and execution.

If more than one profile exists, select the intended environment first:

```bash
loomcog server list
loomcog server use <name-or-server>
loomcog doctor --output json
```

## Run an official template from Excel

```bash
loomcog template list
loomcog template download <template-id> --output-file ./input.xlsx
# Fill the downloaded workbook without changing its structure.
loomcog template validate-file <template-id> ./input.xlsx
loomcog template precheck-file <template-id> ./input.xlsx
# Review the estimate and confirm before submitting.
loomcog template submit-file <template-id> ./input.xlsx \
  --client-request-id <client-request-id>
loomcog run watch <run-id>
loomcog run result-workbook <run-id> --output-file ./result.xlsx
```

## Run an official template with programmatic rows

Use this path only for an explicit JSON or JSONL integration:

```bash
loomcog run validate <template-id> --file ./rows.jsonl
loomcog run precheck <template-id> --file ./rows.jsonl
# Review the estimate and confirm before executing.
loomcog run execute <template-id> --file ./rows.jsonl \
  --client-request-id <client-request-id>
```

## Create and run reusable AI work IR

```bash
loomcog template-spec models text-generate
loomcog template-spec check ./template.spec.json
# Confirm before creating the remote template.
loomcog template-spec create ./template.spec.json --version-note "initial version"
loomcog template-spec download-workbook <template-id> <version-id> \
  --output-file ./input.xlsx
loomcog template-spec validate-workbook <template-id> <version-id> ./input.xlsx
loomcog template-spec precheck-workbook <template-id> <version-id> ./input.xlsx
# Review the estimate and confirm before submitting.
loomcog template-spec submit-workbook <template-id> <version-id> ./input.xlsx \
  --client-request-id <client-request-id>
```

## Publish a private template as a SkillBot

A private template version must have at least one successful run before publication:

```bash
# Confirm before submitting the Listing for review.
loomcog listing publish <template-id> \
  --template-version-id <version-id> \
  --display-name "My SkillBot" \
  --task-fixed-fee 0.1
loomcog creator review list
```

## Discover and run a SkillBot

```bash
loomcog market list --keyword "example"
loomcog market show <listing-id>
loomcog market workbook download <listing-id> --output-file ./input.xlsx
loomcog market workbook validate <listing-id> --file ./input.xlsx
loomcog market workbook quote <listing-id> --file ./input.xlsx
# Review the quote and confirm before the paid run.
loomcog market workbook run <listing-id> --file ./input.xlsx \
  --confirm \
  --client-request-id <client-request-id>
```

<Warning>
  Use a new client request ID for every newly confirmed execution. Reuse one only when retrying the identical confirmed request after an ambiguous failure.
</Warning>

Continue with [Create reusable AI work IR](/documentation/loomloom/private-templates), [Build and use SkillBots](/documentation/loomloom/skillbots-and-market), or the [CLI reference](/developer-reference/loomloom-cli/overview).
