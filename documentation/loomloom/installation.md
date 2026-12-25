---
title: "Install LoomCog"
description: "Install the LoomCog CLI and its agent Skill."
icon: "download"
---

The LoomCog CLI is the developer interface for defining, compiling, executing, and managing AI work as software. Install [Node.js and npm](https://nodejs.org/en/download) first. The npm package installs the CLI; agent Skill setup is optional.

## macOS and Linux

```bash
npm install -g @cogfoundry/loomcog
loomcog --version
```

## Windows PowerShell

```powershell
npm.cmd install -g @cogfoundry/loomcog
loomcog --version
```

## Install the agent Skill

For Codex, install the CLI and matching Skill together:

<Tabs>
  <Tab title="macOS and Linux">
    ```bash
    npx @cogfoundry/loomcog@latest install --agent codex --yes
    ```
  </Tab>
  <Tab title="Windows PowerShell">
    ```powershell
    npx.cmd @cogfoundry/loomcog@latest install --agent codex --yes
    ```
  </Tab>
</Tabs>

For another agent or a shell/PowerShell installation, follow the [official installation guide](https://github.com/cogfoundry-labs/LoomCog/blob/main/docs/quick-start/installation.md). The shell installers require the complete Skill destination through `--skill-dir` or `-SkillDir`; the destination must end in `loomcog`.

## Select a release

To install the beta channel:

<Tabs>
  <Tab title="macOS and Linux">
    ```bash
    npm install -g @cogfoundry/loomcog@beta
    ```
  </Tab>
  <Tab title="Windows PowerShell">
    ```powershell
    npm.cmd install -g @cogfoundry/loomcog@beta
    ```
  </Tab>
</Tabs>

To pin a version, replace `beta` with the npm release version you need.

## Verify the installation

Next, [configure your credentials](/documentation/loomloom/configure-credentials) and run:

```bash
loomcog doctor --output json
```

Installing the CLI does not select a Server or credential.
