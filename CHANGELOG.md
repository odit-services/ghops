# Changelog

All notable changes to this project will be documented in this file.
Versions are based on [Semantic Versioning](http://semver.org/), and the changelog is generated with [Chglog](https://github.com/git-chglog/git-chglog).

## Version History

* [v0.6.1](#v0.6.1)
* [0.7.0](#0.7.0)
* [0.7.1](#0.7.1)
* [v0.6.0](#v0.6.0)
* [v0.5.1](#v0.5.1)
* [v0.5.0](#v0.5.0)
* [v0.4.0](#v0.4.0)
* [v0.3.3](#v0.3.3)
* [v0.3.2](#v0.3.2)
* [v0.3.1](#v0.3.1)
* [v0.3.0](#v0.3.0)
* [v0.2.1](#v0.2.1)
* [v0.2.0](#v0.2.0)
* [v0.1.0](#v0.1.0)

## Changes

<a name="v0.6.1"></a>
### [v0.6.1](https://github.com/odit-services/ghops/compare/v0.6.0...v0.6.1)

> 2026-11-05

#### 🏡 Chore

* **release:** prepare v0.6.1

#### 🚀 Enhancements

* **workflows:** run make test in CI
* **workflows:** weekly automated patch releases on dependency updates
* **workflows:** add renovate with github app authentication
* **workflows:** add trivy image scan gating registry push

#### 🩹 Fixes

* **ci:** use self-hosted runners for ci and lint
* **lint:** resolve golangci-lint findings
* **workflows:** disable setup-go cache on self-hosted runners

<a name="0.7.0"></a>
### [0.7.0](https://github.com/odit-services/ghops/compare/v0.6.1...0.7.0)

> 2026-11-05

#### 🏡 Chore

* **release:** prepare 0.7.0



* versioned tags from releases only, no latest from main

#### 🚀 Enhancements

* **release:** draft first, attach trivy report and sbom, then publish

#### 🩹 Fixes

* **ci:** cache trivy db on runner disk, skip gha cache
* **ci:** native cross-compile, drop gha docker cache, disable setup-go cache

<a name="0.7.1"></a>
### [0.7.1](https://github.com/odit-services/ghops/compare/0.7.0...0.7.1)

> 2026-11-26

#### 🏡 Chore

* **deps:** update renovatebot/github-action action to v46.3.14 ([#8](https://github.com/odit-services/ghops/issues/8))
* **deps:** update renovatebot/github-action action to v46.3.13 ([#4](https://github.com/odit-services/ghops/issues/4))
* **deps:** update github-actions
* **deps:** update ghcr.io/odit-services/ghops docker tag to v0.7.0
* **release:** prepare 0.7.1

#### 🩹 Fixes

* **deps:** update module golang.org/x/crypto to v0.59.0
* **deps:** update module github.com/google/go-github/v79 to v93

#### 💅 Refactors

* Remove tag prefix

#### Pull Requests

* Merge pull request [#7](https://github.com/odit-services/ghops/issues/7) from odit-services/renovate/golang.org-x-crypto-0.x
* Merge pull request [#5](https://github.com/odit-services/ghops/issues/5) from odit-services/renovate/github.com-google-go-github-v79-93.x
* Merge pull request [#2](https://github.com/odit-services/ghops/issues/2) from odit-services/renovate/ghcr.io-odit-services-ghops-0.x
* Merge pull request [#3](https://github.com/odit-services/ghops/issues/3) from odit-services/renovate/major-github-actions

<a name="v0.6.0"></a>
### [v0.6.0](https://github.com/odit-services/ghops/compare/v0.5.1...v0.6.0)

> 2026-11-04

#### 🏡 Chore

* **deps:** upgrade Go toolchain and dependency set
* **release:** prepare v0.6.0

#### 🩹 Fixes

* **ci:** trigger release image build on tags, switch runners to ubuntu-latest
* **e2e:** run kind e2e tests with podman

<a name="v0.5.1"></a>
### [v0.5.1](https://github.com/odit-services/ghops/compare/v0.5.0...v0.5.1)

> 2026-05-02



* **ci:** Streamline to the same style as other operator repos by odit.services

<a name="v0.5.0"></a>
### [v0.5.0](https://github.com/odit-services/ghops/compare/v0.4.0...v0.5.0)

> 2026-05-01



* **api:** modernize scheme registration
* **controller:** clean up reconcile lint issues
* **makefile:** update Shikai version to v1.0.1 and change repository source



* update changelog
* **deps:** upgrade Go toolchain and dependency set
* **release:** prepare v0.5.0



* remove 'latest' tag from build-release workflow
* remove obsolete build.yml
* add build-main and build-release workflows, refresh existing ones



* **makefile:** update Shikai tool paths and add release target



* **build:** add Shikai hooks for YAML generation and release flow



* **controller:** format code for consistency and readability
* **services:** format and clean up Ginkgo tests for DefaultSSHService



* **controller:** dedupe controller test literals
* **controller:** add comprehensive reconcile tests with gomock mocks
* **controller:** fix DeployKey reconcile unit test setup
* **services:** add Ginkgo unit tests for DefaultSSHService

<a name="v0.4.0"></a>
### [v0.4.0](https://github.com/odit-services/ghops/compare/v0.3.3...v0.4.0)

> 2025-10-02

#### 🏡 Chore

* change file permissions for kustomization.yaml
* update changelog
* **deploy:** update deployment manifests
* **kustomization:** change file permissions from executable to non-executable

#### 🩹 Fixes

* **controller:** enhance error handling and retry logic in DeployKey reconciler
* **controller:** handle nil DeployKey object in error handling and log not found cases
* **controller:** check for secret existence before deletion in DeployKey reconciler
* **controller:** reconcile deletion for failed keys
* **controller:** add missing strconv import in deploykey_controller.go
* **controller:** improve GitHub key deletion and creation error handling with rate limit logging
* **controller:** extend success requeue delay and skip recent reconciliations for successful DeployKeys

#### 💅 Refactors

* **controller:** enhance deploykey reconciliation logic with backoff and status checks

#### 🎨 Styles

* **controller:** formatting

<a name="v0.3.3"></a>
### [v0.3.3](https://github.com/odit-services/ghops/compare/v0.3.2...v0.3.3)

> 2025-10-01

#### 🏡 Chore

* add Apache License 2.0 to the repository
* correct capitalization of "Kubernetes" in README
* update README to clarify meaning of "GH" in ghops
* change file permissions for kustomization.yaml
* update changelog
* **deploy:** update deployment manifests

#### 📖 Documentation

* improve README clarity and formatting for GitHub operator instructions
* update README to include additional badges for release date, license, and workflow status

#### 🩹 Fixes

* adjust requeue delay for deploykey handling based on error type

<a name="v0.3.2"></a>
### [v0.3.2](https://github.com/odit-services/ghops/compare/v0.3.1...v0.3.2)

> 2025-08-22

#### 🏡 Chore

* change file permissions for kustomization.yaml
* remove unnecessary release header from changelog template
* update changelog
* **deploy:** update deployment manifests

<a name="v0.3.1"></a>
### [v0.3.1](https://github.com/odit-services/ghops/compare/v0.3.0...v0.3.1)

> 2025-08-22

#### 🏡 Chore

* update changelog
* **deploy:** update deployment manifests

#### 🚀 Enhancements

* **release:** add GitHub Actions workflow for automated release generation

#### 🩹 Fixes

* **deploykey:** handle error when deleting secret after GitHub key creation failure

<a name="v0.3.0"></a>
### [v0.3.0](https://github.com/odit-services/ghops/compare/v0.2.1...v0.3.0)

> 2025-08-22

#### 🏡 Chore

* update changelog
* **deploy:** update deployment manifests

#### 🩹 Fixes

* **deploykey:** delete secret on error during deploy key creation
* **deploykey:** swap public and private key return values in key pair generation
* **kustomization:** change file permissions from executable to read-only
* **sshservice:** swap return values for RSA key pair generation

<a name="v0.2.1"></a>
### [v0.2.1](https://github.com/odit-services/ghops/compare/v0.2.0...v0.2.1)

> 2025-08-22

#### 🏡 Chore

* update changelog
* **deploy:** update deployment manifests
* **kustomization:** change file permissions from 755 to 644

#### 🚀 Enhancements

* **deploykey:** implement retry logic and max retries for DeployKey reconciliation
* **deploykey:** handle failed state and requeue logic in DeployKey reconciler

<a name="v0.2.0"></a>
### [v0.2.0](https://github.com/odit-services/ghops/compare/v0.1.0...v0.2.0)

> 2025-08-22

#### 🏡 Chore

* update changelog
* **deploy:** update deployment manifests
* **kustomization:** change file permissions from 755 to 644

#### 🚀 Enhancements

* **deploykey:** add sample deploy key fields for metadata
* **dockerfile:** add source label for image metadata
* **makefile:** add multiarch docker build target

<a name="v0.1.0"></a>
### v0.1.0

> 2025-08-22

#### 🏡 Chore

* Remove before deploy
* generated stuff
* **ci:** Disable build for now b/c gha has some docker qemu problems
* **deploy:** update deployment manifests
* **deploy:** update deployment manifests
* **deploy:** update deployment manifests
* **deploy:** update deployment manifests
* **dev:** Removed unused resources
* **docker:** Bump image
* **go.mod:** update Go version to 1.25.0
* **workflows:** remove obsolete .test.yml workflow file
* **workflows:** replace test.yml with .test.yml for workflow organization

#### 📖 Documentation

* Update README with secret creation instructions and kubectl command
* Added basic docs

#### 🚀 Enhancements

* Implemented deploy key generation
* Baseline for deploy keys
* **deploykey:** Suport multiple ssh key types
* **dev:** Implemented github actions

#### 🩹 Fixes

* **build:** add QEMU setup step to the build workflow
* **build:** correct docker build context to current directory
* **build:** ensure Docker image tags and labels are correctly set
* **deploy:** correct path in build-yaml target for deployment manifests
* **lint:** update golangci-lint version to v2.4.0
* **makefile:** update GITCHGLOG variable assignment and add comment for multiarch build
* **manager:** Add environment variable reference for GitHub token secret

#### 💅 Refactors

* Split repo into owner and repo
* **dev:** Let gha build stuff for us

#### 🎨 Styles

* Lint run

