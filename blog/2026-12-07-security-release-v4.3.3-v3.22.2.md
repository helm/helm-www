---
title: "Security Release: Helm v4.3.3 and v3.22.2"
slug: "security-release-v4.3.3-v3.22.2"
authors: ["georgejenkins"]
date: "2026-12-07"
---

On 2026-12-06 the Helm project published seven security advisories affecting the Helm CLI and SDK (<https://github.com/helm/helm>).
All seven are fixed in **Helm v4.3.3**, and the six that affect Helm 3 are fixed in **Helm v3.22.2**.
See below for the list of advisories and potential follow-up items.
We recommend that all users upgrade.

Important: addressing the vulnerabilities required altering Helm's behavior, behavior that existing end-user workflows may depend on. Helm may make behavioral (backwards incompatible) changes to address security vulnerabilities, as described by HIP-0004.

Read [Before you upgrade: breaking changes](./2026-12-07-security-release-v4.3.3-v3.22.2.md#before-you-upgrade-breaking-changes) for a description of changes.

<!-- truncate -->

## Summary

Every issue is a vulnerability that may be exposed by untrusted charts, chart repositories, or registries specified by a chart's dependencies.
Exposure is limited if only trusted charts and repositories are used.

One advisory is rated High and affects Helm 4 only. The other six are rated Medium.

Upgrade to:

- **Helm v4.3.3** if you use Helm 4
- **Helm v3.22.2** if you use Helm 3

Two further actions may be needed, covered in [After you upgrade](#after-you-upgrade):

- Rotate any registry credentials that you passed with `--username`/`--password`, if they may have been exposed to an untrusted OCI registry.
- Clear the Helm 4 content cache.

If you embed Helm as a Go library, read [For SDK users](#for-sdk-users).
**SDK embedders who use `registry.ClientOptBasicAuth` are still affected after upgrading.**

## Helm 3 EOL reminder

As described in the [Helm 3 End of Life announcement](/blog/helm-v3-end-of-life), Helm 3 no longer receives feature releases, and will only receive security fixes until February 10th, 2027.

## Advisories

The advisories are listed below. CVE IDs have been requested but have not yet been assigned.

| Advisory | Severity | Summary | Affected | CVE |
| --- | --- | --- | --- | --- |
| [GHSA-7jrj-346p-74mh](https://github.com/helm/helm/security/advisories/GHSA-7jrj-346p-74mh) | High (7.0) | Content-cache poisoning: a repository could plant content under another repository's chart digest | v4 ≤ 4.3.2 only | Pending |
| [GHSA-2hw7-vh8c-mm54](https://github.com/helm/helm/security/advisories/GHSA-2hw7-vh8c-mm54) | Medium (6.9) | Unbounded `index.yaml` and chart download reads exhaust memory | v4 ≤ 4.3.2, v3 ≤ 3.22.1 | Pending |
| [GHSA-93vf-7wpc-3qjq](https://github.com/helm/helm/security/advisories/GHSA-93vf-7wpc-3qjq) | Medium (6.9) | `values.schema.json` `$ref` fetches remote URLs and local files (blind SSRF, memory exhaustion) | v4 ≤ 4.3.2, v3 ≤ 3.22.1 | Pending |
| [GHSA-57p9-mwjh-ccg7](https://github.com/helm/helm/security/advisories/GHSA-57p9-mwjh-ccg7) | Medium (6.9) | A chart archive with a huge number of tar entries exhausts memory | v4 ≤ 4.3.2, v3 ≤ 3.22.1 | Pending |
| [GHSA-pc4m-vgvp-h97q](https://github.com/helm/helm/security/advisories/GHSA-pc4m-vgvp-h97q) | Medium (6.9) | `helm dependency build --verify` accepted dependencies with no provenance file | v4 ≤ 4.3.2, v3 ≤ 3.22.1 | Pending |
| [GHSA-h9jf-x595-f46h](https://github.com/helm/helm/security/advisories/GHSA-h9jf-x595-f46h) | Medium (5.9) | Deeply nested subchart archives reset the decompression limit per archive, exhausting memory | v4 ≤ 4.3.2, v3 ≤ 3.22.1 | Pending |
| [GHSA-qjw6-785x-f32h](https://github.com/helm/helm/security/advisories/GHSA-qjw6-785x-f32h) | Medium (5.9) | `--username`/`--password` were sent to every OCI registry a chart's dependencies named | v4 ≤ 4.3.2, v3 ≤ 3.22.1 | Pending |

Each advisory has the full issue details.

## Before you upgrade: breaking changes

Some of the vulnerabilities required modifying Helm's behavior to address.
These behavioral changes, and their potential impact on users, are listed below.

### 1. `--username`/`--password` only go to the registry on the command line

_Fixes [GHSA-qjw6-785x-f32h](https://github.com/helm/helm/security/advisories/GHSA-qjw6-785x-f32h)._

**What changed.**
Credentials passed with `--username` and `--password` are now only sent to the registry host specified on the command line.
They are *not* sent to the registries of a chart's dependencies, unless a dependency uses that same host.
The command line registry host is the host of an `oci://` chart reference, or the host of the `--repo` URL, as specified on the command line.

OCI registries now behave the same way Helm has handled HTTP chart repository credentials since Helm v3.6.1 ([CVE-2021-32690](https://nvd.nist.gov/vuln/detail/CVE-2021-32690)).

**What breaks.**

- `helm dependency update`, `helm dependency build`, and `helm package --dependency-update` do not specify a registry on the command line.
  As such, the `--username`/`--password` flags are effectively ignored, and Helm now prints a warning if they are used.
- With `helm install`, `helm upgrade`, or `helm template` and `--dependency-update`, a dependency's registry gets the credentials only if it is the same host as the registry on the command line.
- When installing from a local chart directory, no dependency registry gets the credentials.

**What to do instead.**

- **Recommended:** run `helm registry login <host>` for each registry.
  Credentials saved this way are scoped to that host.
- As a backstop, specify `--pass-credentials-all` to restore the old behavior of sending the credentials to every registry.
  **This flag is unsafe, and exists only for backwards compatibility**: the credentials will be sent to any OCI registry a chart specifies in its dependencies.

**Flag changes.**

- `--pass-credentials` is deprecated in favor of `--pass-credentials-all`.
- Both flags now turn off credential scoping for OCI registries as well. Before, they applied only to HTTP repositories.
- `helm push` has no override. Its credentials only ever go to the destination registry.

**An improvement.**
Before, specifying `--username`/`--password` replaced the credential store for the whole command, ignoring any registry credentials specified with `helm registry login`.
Now Helm falls back to the store for other hosts, so credentials from `helm registry login` keep working alongside ad-hoc ones.
With `--pass-credentials-all` the ad-hoc credentials are used for every host, and the store is not consulted.

### 2. JSON Schema no longer supports `$ref`s to external URLs or files

_Fixes [GHSA-93vf-7wpc-3qjq](https://github.com/helm/helm/security/advisories/GHSA-93vf-7wpc-3qjq)._

**What changed.**
Helm no longer resolves `$ref`s in `values.schema.json` that point to `http`, `https`, or `file` locations.
Such a reference fails with:

```text
external schema $ref resolution is not supported: <url>
```

References within the same document (`#/...`) and the chart's own schema work as before.

**What breaks.**
Charts whose schemas reference external schemas, such as a shared URL for Kubernetes definitions, or other files.
These charts now fail `helm install`, `helm upgrade`, `helm template`, and `helm lint`.

**What to do instead.**

- **Chart authors:** copy the referenced definitions into the chart's schema.
- **Chart users** waiting for a fixed chart can pass `--skip-schema-validation`.
  This skips schema validation entirely, not just the external references.

### 3. `helm dependency build --verify` fails when provenance is missing

_Fixes [GHSA-pc4m-vgvp-h97q](https://github.com/helm/helm/security/advisories/GHSA-pc4m-vgvp-h97q)._

**What changed.**
If a dependency's `.prov` file is missing or cannot be fetched, `helm dependency build --verify` now fails.
Previously Helm simply printed `WARNING: Verification not found` and continued without error.
`helm dependency update --verify` has failed in this case since 2017; `build` now matches it.

**What breaks.**
Pipelines that run `helm dependency build --verify` against unsigned dependencies.
This failure is the fix: those dependencies were never verified.

**What to do instead.**
Sign the dependencies, or remove `--verify` if you have decided you don't need verification.

### 4. Chart downloads fail on a digest mismatch (Helm 4 only)

_Fixes [GHSA-7jrj-346p-74mh](https://github.com/helm/helm/security/advisories/GHSA-7jrj-346p-74mh)._

**What changed.**
Helm now hashes every downloaded chart and compares the result with the digest advertised in the repository's index.
If they don't match, the download fails:

```text
chart "<ref>" downloaded content digest mismatched: expected sha256:…, got sha256:…
```

This check applies only to newly downloaded content.
Charts already in the content cache are not checked again; see [Clearing Helm's content cache](#clearing-helms-content-cache-helm-4).

**What breaks.**
Downloading a chart whose digest in the repository index is stale or wrong now fails.
This may simply be a publishing mistake, rather than malicious tampering.
The error shows both the digest from the index and the digest of the downloaded content.

**What to do instead.**
Fix the repository's index, for example by regenerating it with `helm repo index`.

### 5. New size and count limits for charts and repositories

_Fixes [GHSA-h9jf-x595-f46h](https://github.com/helm/helm/security/advisories/GHSA-h9jf-x595-f46h), [GHSA-57p9-mwjh-ccg7](https://github.com/helm/helm/security/advisories/GHSA-57p9-mwjh-ccg7), and [GHSA-2hw7-vh8c-mm54](https://github.com/helm/helm/security/advisories/GHSA-2hw7-vh8c-mm54)._

**What changed.**
Helm now limits the size of charts, repository indexes, and other downloaded content, to prevent unbounded memory growth.
The defaults are set well above what legitimate charts, repositories, and plugins are expected to need.

| Limit | Default | Previous |
| --- | --- | --- |
| Total decompressed chart size, including subcharts | 300 MiB | 100 MiB, reset for each subchart archive |
| Subchart nesting depth | 30 | No limit |
| Tar entries across the whole chart tree | 50,000 | No limit |
| HTTP response body | 1 GiB | No limit |
| Repository index download | 100 MiB | No limit |
| Entries in one repository index | 100,000 | No limit |

**What could break.**
We expect this to be rare, but it can happen with:

- A chart whose subcharts together decompress to more than 300 MiB.
  Before, each archive had its own 100 MiB limit.
- A chart with more than 50,000 tar entries, counting directories.
- A repository index with more than 100,000 entries.
  This limit also applies to cached and local indexes, so it affects `helm search repo` and `helm repo index --merge`.
- A plugin archive, or other file, larger than 1 GiB downloaded over HTTP(S).

**What to do instead.**
There are no CLI flags for these limits.
SDK users can change them through the variables listed in [For SDK users](#for-sdk-users).

**Limited doesn't mean small.**
These limits are intended to put an upper bound on memory use, and avoid "unlimited" memory growth.
They don't prevent Helm from running out of memory within a constrained environment.
Nor does Helm make any guarantees about actual memory use.
Users are still responsible for running Helm in an environment with sufficient memory for their chosen charts and operations.

## After you upgrade

### Rotate exposed registry credentials

If you ran a command that resolves dependencies, such as `helm dependency update` or `helm install --dependency-update`, with `--username`/`--password` against an untrusted chart, or a chart that uses an OCI registry not under your control, those credentials may have been exposed.

_This matters most if the credentials grant write access to a registry, as they could be used to modify content you trust._

In such circumstances you should consider the credentials compromised, and they should be rotated.

### Clearing Helm's content cache (Helm 4)

Out of an abundance of caution, users may wish to clear Helm's content cache to ensure no poisoned content may be present.

A cache that was poisoned before you upgraded stays poisoned: upgrading does not check existing cache entries.
After upgrading Helm 4, clear the content cache:

```bash
rm -Ir "$(helm env HELM_CONTENT_CACHE)"
```

Helm will re-download content as it needs it.

Helm 3 has no content cache and is not affected by GHSA-7jrj-346p-74mh.

## For SDK users

This section collects the API changes for Go programs that import `helm.sh/helm/v4` or `helm.sh/helm/v3`.

### Registry credentials

- **`registry.ClientOptBasicAuth(username, password)` is deprecated, and callers are still affected after upgrading.**
  It keeps the old behavior of sending credentials to every registry, and is now implemented as an explicit opt-in by `registry.ClientOptBasicAuthAllHosts(username, password)`.
- Use `registry.ClientOptBasicAuthForHost(host, username, password)` instead.
  `registry.GetRegistryHost(ref)` returns the host for a chart reference.
- `ClientOptBasicAuth` is marked `//go:fix inline`, so `go fix` rewrites calls to `ClientOptBasicAuthAllHosts`.
  That keeps the unsafe behavior.
  Switching to `ClientOptBasicAuthForHost` is a decision you need to make yourself.

### Schema validation

- External `$ref` resolution is denied, with no opt-in.
- The exported `HTTPURLLoader` type is deprecated: Helm no longer uses it, and it will be removed in a future version.

### Content cache (v4)

- `DiskCache.Put` does not verify its key. Callers must ensure the key is the SHA-256 digest of the chart content.

### Size and count limits

The limits above are package variables:

| Limit | Default | Variable (v4 package; v3 package) |
| --- | --- | --- |
| Total decompressed chart size | 300 MiB | `MaxDecompressedChartSize` (`pkg/chart/loader/archive`; `pkg/chart/loader`) |
| Subchart nesting depth | 30 | `MaxChartDependencyDepth` (same packages) |
| Tar entries across the chart tree | 50,000 | `MaxChartTarEntryCount` (same packages) |
| HTTP response body | 1 GiB | `getter.DefaultMaxHTTPResponseSize` |
| Repository index download | 100 MiB | `repo.MaxIndexGetSize` (`pkg/repo/v1`; `pkg/repo`) |
| Entries in one repository index | 100,000 | `repo.MaxIndexEntries` (same packages) |

- **Breaking in v4.3.3:** `archive.NewBudgetedReader` changed from `(limit int64)` to `(limitBytes int64, limitEntries int)`.
  Code that calls it directly will no longer compile.
  The maintainers accepted this as a deliberate exception for a patch release.
  In v3.22.2 the type is new, so nothing breaks there.
- New: `LoadArchiveFilesWithBudget`, `LoadFilesWithBudget`, `BudgetedReader.ReadWithBudget`, and `getter.WithMaxResponseBodySize`.
- **A getter created with `getter.NewHTTPGetter(...)` has no response size limit** unless you pass `getter.WithMaxResponseBodySize`.
  Getters from `getter.All()` apply the default.

## Acknowledgements

Thank you to the people who reported these issues, including:

- [@thc1006](https://github.com/thc1006) and [@rootaccessgranted](https://github.com/rootaccessgranted) (GHSA-93vf-7wpc-3qjq)
- [@arpitjain099](https://github.com/arpitjain099) (GHSA-57p9-mwjh-ccg7)
- bugbunny.ai (GHSA-93vf-7wpc-3qjq, GHSA-h9jf-x595-f46h)

Thank you as well to the reporters who chose not to be named.

If you find a security issue in Helm, please report it as described in Helm's [security policy](https://github.com/helm/community/blob/main/SECURITY.md).
