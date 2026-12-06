# Publishing to the VS Code Marketplace and Open VSX — Setup & Runbook

This document records how this extension is published to the VS Code Marketplace, Open VSX and GitHub Releases with **Trusted Publishing** on both marketplaces: no tokens are stored anywhere.

## Table of Contents <!-- omit in toc -->

- [Legenda](#legenda)
- [What the pipeline does](#what-the-pipeline-does)
- [One-time setup](#one-time-setup)
  - [0. Prerequisites](#0-prerequisites)
  - [1. GitHub environment](#1-github-environment)
  - [2. VS Code Marketplace Trusted Publishing policy](#2-vs-code-marketplace-trusted-publishing-policy)
  - [3. Open VSX trusted publisher](#3-open-vsx-trusted-publisher)
- [How the authentication works](#how-the-authentication-works)
- [Release runbook](#release-runbook)
- [Verify a release](#verify-a-release)
- [Troubleshooting](#troubleshooting)
- [Maintenance](#maintenance)

## Legenda

All values below are **examples** used consistently throughout the document. When reusing this guide, substitute each example with your own value everywhere it appears.

| Value                    | Where it comes from                                        | Example value         |
| ------------------------ | ---------------------------------------------------------- | --------------------- |
| Marketplace publisher ID | created at <https://marketplace.visualstudio.com/manage>   | `my-publisher`        |
| Open VSX namespace       | created at <https://open-vsx.org/user-settings/namespaces> | `my-publisher`        |
| GitHub user / org name   | your GitHub account                                        | `vscode-publisher`    |
| GitHub repository name   | the extension's repo                                       | `my-vscode-extension` |
| Workflow file name       | file under `.github/workflows/`                            | `publish.yml`         |
| GitHub environment name  | GitHub → Settings → Environments → New environment         | `marketplace-publish` |

---

## What the pipeline does

Pushing a git tag that matches the `version` in `package.json` (e.g. `1.2.3`) triggers `.github/workflows/publish.yml`. The job verifies that the tag equals the `package.json` version, packages `<name>-<version>.vsix`, attaches it to the GitHub release, then publishes **that exact VSIX** to the VS Code Marketplace and to Open VSX.

```text
git tag X.Y.Z + push
        │
        ▼
GitHub Actions (publish.yml, environment marketplace-publish, id-token: write)
        │
        ├─► GitHub release      ← VSIX attached
        │
        ├─► vsce publish --oidc ──► VS Code Marketplace (Trusted Publishing policy)
        │
        └─► ovsx publish --trusted-publishing ──► Open VSX (trusted publisher)
```

The steps run in order in one job: if the Marketplace step fails, the Open VSX step is skipped.

---

## One-time setup

The setup has four parts: the accounts, a GitHub environment, and one trust registration on each marketplace.

### 0. Prerequisites

The accounts and fields below must exist before any trust can be registered.

- **Marketplace publisher** `my-publisher` at <https://marketplace.visualstudio.com/manage>.
- **Open VSX namespace** `my-publisher`, owned by you (being a contributor is not enough), with the Eclipse Publisher Agreement signed.
- **`publisher` in `package.json`** set to `my-publisher`, with exactly the same case as the Open VSX namespace: Open VSX compares it case-sensitively. `vsce package` silently succeeds without it, but publishing fails.
- **The extension already exists on Open VSX** with at least one active version. Open VSX rejects a trusted publisher for an extension that does not exist yet, so the very first version must be published with a personal access token (`npx ovsx publish <vsix> -p <token>`).

### 1. GitHub environment

The environment is what restricts publishing to tag pushes: both marketplaces trust any branch or tag that runs the registered workflow, unless the registration pins an environment.

1. GitHub → Settings → Environments → **New environment** → `marketplace-publish`.
2. **Deployment branches and tags** → rule type **Tag**, pattern **`*`**. ⚠️ A pattern like `v*` matches nothing if your tags are bare (`1.2.3`), and the page's "Currently applies to N tags" counter is the tell.

![GitHub Environment](./images/github_environment.png)

The publish job declares `environment: marketplace-publish`, which puts the environment claim into GitHub's OIDC token.

### 2. VS Code Marketplace Trusted Publishing policy

<https://marketplace.visualstudio.com/manage> → `my-publisher` → **Trusted Publishing** → **Create**:

| Field            | Value                          |
| ---------------- | ------------------------------ |
| Policy name      | any, e.g. `Release workflow`   |
| Provider         | GitHub Actions                 |
| Repository owner | `vscode-publisher`             |
| Repository       | `my-vscode-extension`          |
| Workflow         | `publish.yml` (file name only) |
| Environment      | `marketplace-publish`          |

For a **private** repository, the configured workflow must exchange a token within 48 hours of creating the policy; the first successful exchange activates it permanently. Public repositories have no such limit.

### 3. Open VSX trusted publisher

<https://open-vsx.org> → Settings → **Trusted Publishers** → register:

| Field                     | Value                 |
| ------------------------- | --------------------- |
| Namespace                 | `my-publisher`        |
| Publisher                 | GitHub                |
| Extension                 | the extension name    |
| Organization or User name | `vscode-publisher`    |
| Repository name           | `my-vscode-extension` |
| Workflow filename         | `publish.yml`         |
| Environment name          | `marketplace-publish` |

For a private repository the dialog shows a one-time **registration code** instead: store it as the `OVSX_REGISTRATION_CODE` secret, pass it to the first trusted publish, and remove it afterwards. It expires after 7 days.

---

## How the authentication works

Both marketplaces implement the same OpenID Connect (OIDC) exchange. A job with `id-token: write` can ask GitHub for a signed, short-lived identity token that says which repository, workflow and environment it runs in. Only GitHub can sign it, so it cannot be forged; each token can be exchanged only once.

```mermaid
sequenceDiagram
    autonumber
    participant W as GitHub Actions job
    participant G as GitHub OIDC provider
    participant M as Marketplace / Open VSX
    W->>G: request OIDC token (id-token: write)
    G-->>W: signed JWT: repo, workflow, environment
    W->>M: exchange JWT (vsce --oidc / ovsx --trusted-publishing)
    M->>M: verify signature, match repo + workflow + environment<br/>against the registered policy
    alt match
        M-->>W: short-lived publishing token
        W->>M: upload VSIX
    else no match
        M-->>W: rejected
    end
```

| Property              | VS Code Marketplace            | Open VSX                               |
| --------------------- | ------------------------------ | -------------------------------------- |
| CLI flag              | `vsce publish --oidc`          | `ovsx publish --trusted-publishing`    |
| Issued token lifetime | 15 minutes                     | 5 minutes, scoped to the one extension |
| Registered on         | publisher → Trusted Publishing | Settings → Trusted Publishers          |

If `OVSX_PAT` is set in the job, `ovsx` uses the token instead of trusted publishing, so the workflow must not pass it.

---

## Release runbook

The only routine part.

```shell
# 1. Bump "version" in package.json (and add a CHANGELOG entry)
# 2. Commit and push, then:
git tag X.Y.Z
git push origin X.Y.Z
```

---

## Verify a release

A successful publish alone does not prove trusted publishing was used. On Open VSX, the version page shows a rocket next to **Published by**, and the API response for the version has `publishedWithTrustedPublishing: true`:

```shell
curl -s https://open-vsx.org/api/my-publisher/<extension>/X.Y.Z | jq .publishedWithTrustedPublishing
```

---

## Troubleshooting

| Symptom                                                      | Cause                                                                                           | Fix                                                                    |
| ------------------------------------------------------------ | ----------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------- |
| `ERROR: git tag 'X.Y.Z' does not match package.json version` | tag pushed without bumping `package.json`                                                       | bump the version, commit, push, then tag the new commit                |
| `vsce publish`: `Missing extension "publisher"`              | no `publisher` in `package.json`                                                                | add it                                                                 |
| vsce fails to start on the runner                            | vsce 4 needs Node 22                                                                            | `actions/setup-node` with `node-version: "22"`                         |
| Open VSX: `No trusted publisher matches the presented token` | owner, repo, workflow or environment differs from the registration, or no active version exists | re-check the registration (it cannot be edited: delete and recreate)   |
| Open VSX rejects the token although names match              | `publisher` in `package.json` differs in case from the namespace                                | match the namespace's case exactly                                     |
| Rerun fails at the Marketplace step after Open VSX failed    | the version is already on the Marketplace                                                       | publish the release VSIX to Open VSX by hand, or release a new version |

## Maintenance

Nothing rotates or expires: both registrations are permanent while the repository, the workflow file name and the environment stay the same.

Rename the workflow file, move the repository or rename the environment, and both registrations must be deleted and created again.
