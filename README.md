# Ansible Offline Package Provisioner

An Ansible-driven system for installing user-requested software on Linux hosts that cannot access package repositories directly.

The **control node** has network access. It discovers each managed host, resolves the requested packages for that host's Linux distribution, downloads the required package artifacts, builds a verifiable bundle, transfers it over SSH, and installs it using the target's native package manager with external repositories unavailable during the installation transaction.

> **Project status: Design blueprint**  
> This README describes the intended architecture and implementation plan. It does not claim that the roles, download backends, or installation workflows have already been implemented or tested.

---

## Table of contents

- [Goals](#goals)
- [Non-goals](#non-goals)
- [Architecture](#architecture)
- [End-to-end workflow](#end-to-end-workflow)
- [Supported platforms](#supported-platforms)
- [Runtime package input and discovery](#runtime-package-input-and-discovery)
- [Dependency resolution and acquisition](#dependency-resolution-and-acquisition)
- [Artifact and cache design](#artifact-and-cache-design)
- [Transfer and offline installation](#transfer-and-offline-installation)
- [Security and integrity](#security-and-integrity)
- [Ansible project structure](#ansible-project-structure)
- [Execution and concurrency model](#execution-and-concurrency-model)
- [Failure handling and reporting](#failure-handling-and-reporting)
- [Implementation roadmap](#implementation-roadmap)
- [Acceptance test plan](#acceptance-test-plan)
- [Open design decisions](#open-design-decisions)

---

## Goals

1. Accept package names at runtime. Package names must not need to be hardcoded into Ansible roles or predefined package groups.
2. Manage a mixed Linux fleet by selecting the appropriate package backend for each target.
3. Search the target's configured, trusted repositories when a requested package name is not an exact match.
4. Ask the operator to resolve ambiguous package matches during interactive runs.
5. Resolve and acquire the complete set of **required** package dependencies for an offline installation.
6. Download artifacts on the connected side, not from the offline managed hosts.
7. Transfer artifacts to managed hosts using Ansible over SSH.
8. Reuse artifacts through a shared content-addressed cache while keeping deployment manifests and state specific to each host.
9. Verify artifact integrity and package authenticity before installation.
10. Install from a local package repository without silently falling back to external repositories.
11. Verify the resulting package state and produce a deployment report.
12. Support noninteractive execution later, including CI/CD, without changing the core roles.

## Non-goals

- Implementing a new package manager or dependency solver.
- Searching the public internet and downloading arbitrary binaries from search results.
- Automatically selecting an unverified package merely because its name resembles the requested name.
- Supporting every Linux distribution in the first release.
- Disabling repository signature checks to make an offline installation succeed.
- Guaranteeing automatic rollback of every package-manager transaction. Package managers and package scripts can make changes that are not universally reversible.

---

## Architecture

The control node orchestrates the workflow. Package discovery and dependency resolution must use repository metadata and package state appropriate to the target environment; the control node's own installed packages must not be treated as a substitute for the target's state.

```text
                         OPERATOR
                             |
                   Runtime package request
                             |
                             v
                   ANSIBLE CONTROL NODE
              +-----------------------------+
              | Input and orchestration    |
              | Inventory / OS discovery  |
              | Package discovery          |
              | Interactive approval       |
              | Resolver backends          |
              | Shared artifact cache      |
              | Bundle and integrity data  |
              +-----------------------------+
                    |          |          |
              SSH / Ansible SSH / Ansible SSH / Ansible
                    |          |          |
                    v          v          v
                TARGET A   TARGET B   TARGET C
                Ubuntu     Debian     Rocky Linux
                APT        APT        DNF
                    |          |          |
                    v          v          v
               Local bundle Local bundle Local bundle
                    |          |          |
                    v          v          v
               Offline install and verification
```

### Core design principles

- **Resolve per compatibility environment.** Do not assume that two systems are compatible just because both use APT or both use DNF.
- **Separate software intent from package identity.** The operator requests software; the target repository determines the package name that provides it.
- **Use native package managers.** APT and DNF remain responsible for dependency semantics and installation transactions.
- **Keep resolution separate from installation.** Downloading a package is not proof that the bundle is complete or safe to install.
- **Make artifacts immutable after validation.** A validated artifact must not be silently changed before deployment.
- **Fail closed.** Missing dependencies, invalid checksums, untrusted package sources, or unresolved ambiguity must stop the deployment.

---

## End-to-end workflow

The implementation is divided into these stages:

1. **Collect input** — get the target selection, requested package names, version policy, dependency policy, and cache/retention options.
2. **Discover targets** — collect OS family, distribution, release, architecture, package manager, enabled repositories, and relevant installed-package information.
3. **Build compatibility groups** — group only targets whose package resolution context is compatible.
4. **Refresh or validate repository metadata** — use the approved repository configuration for each target environment.
5. **Discover package candidates** — try exact package lookup, capability/provider lookup where supported, then repository search.
6. **Obtain operator approval** — ask the operator to choose when there are multiple plausible candidates or a non-exact alternative.
7. **Resolve dependencies** — compute the required dependency closure using the appropriate native package ecosystem.
8. **Acquire artifacts** — reuse verified cache entries and download missing artifacts.
9. **Validate and assemble bundles** — verify package identities, versions, architectures, repository origin, checksums, and required metadata.
10. **Create host deployment manifests** — record the exact artifact set and intended package state for each target.
11. **Transfer bundles** — copy the bundle to a staging directory on each target over SSH.
12. **Verify remote artifacts** — check checksums and repository metadata before installation.
13. **Review the package transaction** — identify installs, upgrades, downgrades, and removals.
14. **Install offline** — expose only the local bundle repository to the package-manager transaction.
15. **Verify and report** — compare the requested and resolved package state with the actual installed state.
16. **Clean up or retain** — apply the configured retention policy and preserve deployment records.

---

## Supported platforms

### Initial implementation scope

| Distribution family | Initial targets | Package backend | Package format |
|---|---|---|---|
| Debian family | Ubuntu and Debian | APT | `.deb` |
| RHEL family | RHEL-compatible distributions such as Rocky Linux and AlmaLinux | DNF | `.rpm` |

The exact distribution releases and CPU architectures supported by a release must be declared and tested. Do not infer support for every release or architecture merely because it uses APT or DNF.

### Later extensions

| Distribution | Package manager | Package format |
|---|---|---|
| Alpine Linux | APK | `.apk` |
| openSUSE / SUSE | Zypper | RPM |
| Arch Linux | Pacman | `.pkg.tar.*` |

Each additional family requires its own discovery, dependency-acquisition, repository-construction, signature-verification, and offline-installation implementation.

### Compatibility fingerprint

Every target should be assigned a compatibility fingerprint containing at least:

- Distribution identifier and OS family.
- Distribution release/version.
- CPU architecture.
- Package manager and relevant version.
- Enabled repository identities and configuration.
- Repository metadata snapshot or equivalent freshness identity.
- Package policy, including dependency and version-selection policy.

The installed package state may also affect resolution. It must be considered when selecting the resolver workflow, even if the first implementation chooses to create portable bundles containing the full required dependency closure.

Targets may share a bundle only when the resolved package set and its compatibility requirements are demonstrably suitable for both targets.

---

## Runtime package input and discovery

### Runtime input

The operator supplies package names when launching the workflow or through an interactive prompt. Package names are input data, not a hardcoded catalogue in the roles.

The input contract should eventually support:

- One or more requested software/package names.
- Target inventory group or host selection.
- Version policy: repository candidate at acquisition time by default, with the exact resolved version recorded and pinned in the deployment manifest.
- Dependency policy: required dependencies by default; recommended/weak/suggested dependencies controlled separately.
- Artifact retention policy.
- Interactive or noninteractive operation.

Ansible prompts are suitable for interactive runs. CI/CD runs must provide variables noninteractively and must not wait for a human response.

### Package discovery order

For each compatibility group, discovery should proceed in this order where supported by the native package ecosystem:

1. Exact package-name lookup.
2. Provider/capability lookup, such as a package providing a command or virtual capability.
3. Search by package name and summary/description.
4. Candidate comparison and operator approval.

Search results must come from the target's configured and trusted repositories. A public web search result or arbitrary download URL is not an acceptable package candidate.

### Interactive approval policy

- An exact, unambiguous package match can be accepted automatically.
- Multiple plausible candidates must be displayed with package name, description, version, architecture, repository, and relevant provider information.
- A non-exact alternative requires operator approval.
- No candidate means a clear failure with diagnostic information.
- A noninteractive run must fail on ambiguity unless an approved mapping is already available.
- Never install the first fuzzy-search result automatically.

### Resolution mapping cache

Approved mappings may be reused, but the mapping must be scoped to the environment in which it was approved. Its key should include the requested term, distribution/release, architecture, and repository context. A mapping must be reconsidered when the repository context or relevant package metadata changes.

The mapping cache is a convenience; it is not proof that a package remains available or trustworthy. Validate the candidate again during acquisition.

---

## Dependency resolution and acquisition

Dependency resolution is one of the hardest parts of this project. The provisioner must not attempt to recreate APT or DNF dependency logic in Ansible YAML.

### Debian / Ubuntu backend

The APT backend must use repository metadata and target-compatible package state. `apt-offline` is a candidate workflow because it supports collecting a request from a disconnected system and retrieving the required data/packages from a connected system. An alternative is an isolated APT resolver environment configured for the target release, architecture, repositories, and package state.

The implementation must prove that the resulting bundle contains everything needed for the planned offline transaction. It must also decide how the helper itself is made available when the target does not already have it.

For an offline local repository, the bundle must include the package artifacts and repository metadata needed by APT. Authenticity should be rooted in trusted repository metadata and signing keys, not an assumption that individual Debian package files carry the same signature model as RPM packages.

### RHEL / Rocky / AlmaLinux backend

The DNF backend should use a resolver environment matching the target release, architecture, repository configuration, and relevant package state. DNF's download functionality and dependency-resolution options are candidates for acquiring the bundle.

The implementation must distinguish between dependencies that happen to be installed in the resolver environment and dependencies that must be present in a portable offline bundle. A clean or deliberately controlled resolver environment is preferable to relying on the control node's installed package state.

For an offline local repository, generate and include repository metadata suitable for DNF. Verify RPM signatures against trusted keys before installation.

### Dependency policy

The default policy is:

- Include the requested packages.
- Include the complete set of required dependencies needed for the intended transaction.
- Exclude optional recommendations, weak dependencies, and suggestions by default unless explicitly enabled.
- Record the exact selected package versions and architectures.

For the first implementation, prefer a complete required-dependency bundle rather than optimizing each transfer to include only packages missing from an individual host. This simplifies reuse and makes bundles more predictable. It does not remove the need to validate the final package-manager transaction against the target's actual state.

### Version policy and reproducibility

“Latest” means the best candidate available from the approved repository metadata used during acquisition. It must not mean “whatever happens to be latest when the offline target eventually installs.”

Record the exact package versions, architectures, repository identities, and metadata snapshot used for resolution. The installation should use those resolved artifacts rather than silently selecting newer versions.

A repository snapshot or equivalent immutable metadata reference is strongly preferred for repeatable deployments.

---

## Artifact and cache design

The cache has two layers with different responsibilities.

### 1. Shared artifact cache

The shared cache stores downloaded package artifacts once and reuses them across compatible deployments.

Design requirements:

- Content-address artifacts by cryptographic digest, preferably SHA-256.
- Store package metadata alongside each artifact: ecosystem, name, version, architecture, source repository, and checksum.
- Verify a cached artifact before reuse.
- Do not overwrite an existing content-addressed artifact with different bytes.
- Use safe temporary downloads followed by atomic placement after validation.
- Use locking or equivalent coordination so concurrent jobs do not corrupt the same cache entry.
- Apply a retention and garbage-collection policy based on references from deployment manifests.

The cache may organize entries by distribution/release/architecture for easier administration, but the artifact identity itself should be based on content. This allows identical files to be deduplicated without confusing compatibility metadata.

### 2. Host-specific deployment cache

Each host has a deployment manifest describing what that host needs and which shared artifacts satisfy the request.

The host-specific record should include:

- Host identity and compatibility fingerprint.
- Requested software/package names.
- Approved name-to-package selections.
- Resolved package names, versions, architectures, and repository origins.
- Dependency policy and dependency closure.
- Artifact checksums or references to shared-cache entries.
- Repository metadata/snapshot identity.
- Bundle identity and creation time.
- Deployment state and verification result.

Do not duplicate package binaries in every host record. Store references to shared artifact objects.

### Cache invalidation

A prior deployment record must not be reused blindly. Re-resolve or invalidate it when relevant inputs change, including:

- Distribution release or architecture.
- Repository configuration, enabled repositories, or metadata snapshot.
- Requested package list.
- Version policy or resolved package version.
- Dependency policy.
- Package-manager behavior that changes the transaction.

A host's installed-package state can affect whether an artifact is needed for a particular transaction. The first release should favor complete required-dependency bundles for reuse, while still checking the target's current package state before installation.

---

## Transfer and offline installation

### Transfer

Use Ansible's SSH connection and file-transfer capabilities for the initial implementation.

- `copy` is suitable for transferring a staged bundle from the control node to a managed host.
- `fetch` is suitable if a target-generated request or state file must be returned to the control node.
- `synchronize` may be considered later for large bundles or repeated directory synchronization where rsync is available and appropriate.

Transfer to a controlled staging directory. Verify the files on the target before exposing them to the package manager.

SSH provides transport; it does not resolve dependencies, verify package trust by itself, or perform the installation.

### Local repository installation

Prefer constructing a temporary local repository over passing a large unordered collection of package files directly to a low-level installer.

- Debian/Ubuntu: provide APT-compatible local repository metadata and configure the transaction to use only the local bundle source.
- RHEL-compatible: provide DNF-compatible local repository metadata and enable only the local bundle repository for the offline transaction.

External repository fallback must be prevented during installation. If a required artifact is missing, the transaction must fail rather than access the internet or an unintended internal repository.

### Transaction review

Before applying changes, capture or display the package-manager transaction plan. Report:

- Packages to install.
- Packages to upgrade or downgrade.
- Packages to remove.
- Dependency packages to be added.
- Expected package versions.
- Available disk space where practical.

The default policy should reject unexpected removals and require explicit approval for destructive or surprising changes. Do not treat a successful package-manager exit status as the only verification signal.

### Cleanup and retention

Staged files can be removed after successful verification if the operator selected that policy. Retain deployment manifests and reports according to the configured retention policy. Failed deployments should preserve enough diagnostic data to investigate and safely retry.

---

## Security and integrity

Offline deployment still has a software supply-chain risk. The absence of internet access on the managed host does not make an untrusted package safe.

Required controls:

1. **Trusted repositories only.** Package discovery and acquisition must use explicitly approved repository configuration.
2. **Package authenticity.** Preserve the package ecosystem's native trust model. For APT, validate signed repository metadata and package hashes against trusted signing keys. For RPM, validate package signatures against approved GPG keys.
3. **Artifact integrity.** Record SHA-256 checksums in a bundle manifest and verify them both before transfer and after transfer.
4. **Immutable bundles.** Do not modify validated artifacts in place. A changed artifact is a new artifact with a new digest.
5. **No insecure fallback.** Do not disable signature checks or allow online repository fallback to make an incomplete bundle install.
6. **Least privilege.** Use SSH identities and privilege escalation with only the permissions needed for deployment.
7. **Input validation.** Treat package names, host selections, and operator input as data. Do not concatenate untrusted input into shell commands.
8. **Auditability.** Record who requested the deployment, targets, selected candidates, repository context, artifact digests, transaction plan, and results. Do not log secrets.
9. **Cache isolation.** Protect the shared artifact cache from untrusted writes. A checksum proves integrity relative to a manifest; it does not independently prove publisher authenticity.

---

## Ansible project structure

The following is the proposed logical structure. It can be adjusted as the implementation develops.

```text
ansible-offline-provisioner/
├── README.md
├── ansible.cfg
├── inventories/
│   ├── production/
│   └── lab/
├── playbooks/
│   └── provision-offline-packages.yml
├── vars/
│   ├── defaults.yml
│   └── repository-policy.yml
├── roles/
│   ├── input/
│   ├── discovery/
│   ├── repository_validation/
│   ├── package_search/
│   ├── package_approval/
│   ├── dependency_resolution/
│   ├── acquisition/
│   ├── artifact_cache/
│   ├── bundling/
│   ├── transfer/
│   ├── offline_install/
│   ├── verification/
│   └── reporting/
├── resolver-environments/
│   ├── apt/
│   └── dnf/
├── cache/
│   ├── artifacts/
│   ├── mappings/
│   └── deployments/
└── reports/
```

### Role responsibilities

| Role | Responsibility |
|---|---|
| `input` | Collect and validate runtime requests and options. |
| `discovery` | Gather target OS, release, architecture, package-manager, repository, and installed-state facts. |
| `repository_validation` | Validate enabled repositories, keys, metadata freshness, and approved sources. |
| `package_search` | Search exact names, providers/capabilities, and repository descriptions. |
| `package_approval` | Present ambiguous candidates and record operator decisions. |
| `dependency_resolution` | Calculate the required dependency closure for each compatibility group. |
| `acquisition` | Download package artifacts using the appropriate backend. |
| `artifact_cache` | Verify, store, deduplicate, lock, and retrieve shared artifacts. |
| `bundling` | Assemble local repository metadata, manifests, checksums, and bundle records. |
| `transfer` | Transfer bundles to target staging directories over SSH. |
| `offline_install` | Review and execute package-manager transactions using only local bundle repositories. |
| `verification` | Verify installed names, versions, architectures, and expected package state. |
| `reporting` | Produce per-host and overall deployment results. |

These roles are responsibility boundaries, not a requirement to create a separate playbook for every stage. A single entry-point playbook should orchestrate them.

---

## Execution and concurrency model

Ansible normally runs tasks against inventory hosts, often in parallel. Interactive package approval and shared cache mutation need explicit orchestration.

### Controller-side orchestration

The following work should be performed in a controlled controller-side stage:

- Normalize runtime input.
- Build compatibility groups.
- Search and resolve package candidates per compatibility group.
- Collect interactive approval once per relevant group, not once per host.
- Coordinate cache lookups and downloads.
- Assemble immutable bundles and host deployment manifests.

Delegating a task to localhost does not automatically make it a globally serialized task. Delegation changes where a task executes; it does not eliminate parallel execution or shared-file races. Use explicit orchestration, serialization, and cache locking where required.

### Managed-host stage

The managed-host stage should:

- Validate prerequisites and privilege escalation.
- Receive its assigned bundle.
- Verify the transferred artifacts.
- Review and execute the local-only package transaction.
- Verify installed state.
- Return a structured result.

### Idempotency

A repeated run with the same target fingerprint, package request, repository snapshot, version policy, and dependency policy should reuse validated artifacts and avoid unnecessary changes. A deployment should distinguish between:

- Already satisfied: requested versions are installed and no transaction is needed.
- Ready to install: a valid local bundle is available.
- Changed: installation modified the host.
- Failed: prerequisites, resolution, integrity, transaction, or verification failed.

---

## Failure handling and reporting

A failure must identify the stage and affected host or compatibility group. Do not convert errors into silent skips.

Expected failure categories include:

- SSH connection or privilege-escalation failure.
- Unsupported distribution/release/architecture.
- Missing or invalid repository configuration.
- Stale or unavailable repository metadata.
- No package candidate found.
- Ambiguous candidate in noninteractive mode.
- Dependency resolution failure.
- Missing package artifact.
- Signature or checksum verification failure.
- Insufficient disk space.
- Unexpected package removals or transaction changes.
- Offline installation failure.
- Post-install verification failure.

The final report should include:

- Deployment identifier and timestamp.
- Requested packages.
- Target host and compatibility fingerprint.
- Resolved package names and exact versions.
- Bundle identifier and artifact checksums.
- Cache hit/miss information.
- Transaction summary.
- Installation and verification status.
- Failure details and useful remediation hints.

Use per-host results and an overall summary. A partially successful fleet deployment must not be reported as a complete success.

---

## Implementation roadmap

Build a working vertical slice before implementing every role.

| Milestone | Scope | Exit criteria |
|---|---|---|
| 1. Input and discovery | Runtime package input, SSH preflight, facts, compatibility fingerprints | A run accepts package names and produces an accurate target inventory report. |
| 2. Package discovery | APT/DNF searches, candidate display, interactive approval, mapping persistence | Ambiguous results cannot be installed without approval. |
| 3. Dependency acquisition | First APT and DNF resolver backends, complete required dependency acquisition | A validated bundle can be created for each supported compatibility group. |
| 4. Artifact management | Shared content-addressed store, host manifests, checksums, cache invalidation | Repeated compatible deployments reuse verified artifacts. |
| 5. Distribution | SSH transfer and remote integrity checks | Each target receives only its compatible bundle. |
| 6. Offline installation | Local repository metadata, transaction review, external source isolation | Installation succeeds with external repository access unavailable. |
| 7. Verification and reporting | Package-state checks and deployment reports | Success, partial success, and failure are distinguished accurately. |

### Recommended first vertical slice

Start with one Ubuntu target and one requested package, such as `curl`:

1. Collect the request.
2. Discover the target's distribution, release, and architecture.
3. Confirm that the target's configured repository metadata is usable.
4. Resolve the exact package candidate.
5. Acquire the package and required dependencies on the connected side.
6. Assemble and validate a local APT repository bundle.
7. Transfer and checksum-verify the bundle.
8. Install with external repositories unavailable.
9. Verify the installed package version.

After this works reliably, add interactive alternative selection, cache reuse, a second Ubuntu target, and then the DNF backend.

---

## Acceptance test plan

| Scenario | What it validates |
|---|---|
| Ubuntu target requests an exact package such as `curl` | Basic APT discovery and acquisition. |
| Ubuntu request returns multiple plausible candidates | Interactive approval and mapping persistence. |
| Rocky/RHEL-compatible target requests `curl` | DNF backend and RPM bundle creation. |
| Two compatible Ubuntu targets request the same package set | Shared artifact reuse. |
| Compatible targets have different installed package states | Bundle completeness and target transaction handling. |
| Repository metadata changes between runs | Cache invalidation and re-resolution. |
| A package does not exist in configured repositories | Clear failure without arbitrary internet search. |
| An ambiguous request is run noninteractively | Safe failure instead of arbitrary selection. |
| An artifact is modified after acquisition | Checksum or signature verification blocks deployment. |
| A required dependency is missing from the bundle | Offline transaction fails without external fallback. |
| External network access is disabled during installation | Genuine offline installation. |
| The transaction proposes an unexpected removal | Destructive change is blocked or requires explicit approval. |
| The same deployment is run twice | Idempotency and cache reuse. |
| One host fails while others succeed | Accurate per-host and overall reporting. |

---

## Open design decisions

These decisions must be settled and tested during implementation rather than hidden behind assumptions:

1. **APT acquisition mechanism:** choose between an `apt-offline`-based request/response workflow and an isolated APT resolver environment that accurately represents the target's package state and repositories.
2. **DNF resolver construction:** decide how to reproduce target repository configuration, architecture, release, and package state in an isolated resolver environment.
3. **Repository snapshot strategy:** determine whether to use immutable repository snapshots, an internal mirror, or another reliable metadata-pinning approach.
4. **Bootstrap:** define how to handle targets missing Python, package-manager helpers, signing keys, or other prerequisites.
5. **Bundle completeness:** specify exactly how required dependencies are included, including dependencies already installed on a resolver or target.
6. **Interactive approvals:** decide how approvals are recorded, versioned, audited, and invalidated when repository context changes.
7. **Transaction approval:** define which upgrades, downgrades, and removals are permitted automatically.
8. **Retention:** define artifact, manifest, log, and report retention and garbage collection.
9. **Concurrency:** define cache locks and safe behavior when multiple provisioning runs acquire the same artifact simultaneously.

These are implementation requirements, not reasons to build a custom dependency solver.

---

## Design principles to keep

- Ansible orchestrates; APT and DNF resolve and install.
- Package names are runtime input, not a static catalogue.
- Search configured repositories; do not install arbitrary search results.
- Ask before selecting ambiguous alternatives.
- Resolve packages for the target's actual compatibility environment.
- Store artifacts once and keep host-specific deployment manifests separately.
- Pin the resolved package versions and record repository context.
- Verify authenticity and integrity before installation.
- Make external repository fallback impossible during an offline transaction.
- Prefer correctness and reproducibility before optimizing download size.
