# lim-paket-fetched-from-examples

Fixture repo for **LIM-42958** — Paket dependency source attribution (`FetchedFrom`) + `VersionResolution`.

Each folder is an independent Paket cluster (`paket.lock` + `paket.dependencies` + `paket.references`)
that exercises one attribution path. The LIM SCA extractor reads the per-section `remote:` URL from
`paket.lock` and classifies each dependency under `DependencyType.NuGet`.

All Paket dependencies are stamped `VersionResolution.LockFile` (versions come from `paket.lock`).

## Expected attribution matrix

| Folder | Package | `remote:` feed | `FetchedFromSource` |
|--------|---------|----------------|---------------------|
| `public-feed/` | Newtonsoft.Json, Serilog | `api.nuget.org` | `PublicRegistry` |
| `private-feed/` | InternalLib | `mycompany.jfrog.io` (Artifactory) | `RemoteUrl` → `PrivateRegistry` downstream* |
| `multi-group/` | Newtonsoft.Json | `api.nuget.org` | `PublicRegistry` |
| `multi-group/` | MyBuildTool (Build group) | `mycompany.jfrog.io` | `RemoteUrl` → `PrivateRegistry` downstream* |
| `multi-feed-conflict/` | FSharp.Core (Main **and** Build, different feeds) | ambiguous | `Unknown` (source cleared — not confidently misattributed) |

\* Private feeds resolve to `RemoteUrl` at extraction; the shared downstream promotion (LIM-42291)
maps them to `PrivateRegistry` using the customer's configured artifact servers. Never guessed at
extraction time.

## Notes

- Feed hostnames like `mycompany.jfrog.io` / `apiiro.jfrog.io` are illustrative placeholders — no
  network access is performed; the extractor only parses the lock file text.
- `multi-feed-conflict/` documents the name-keyed dedup edge: the same package name appearing in two
  sections with different feeds is attributed `Unknown` rather than to whichever section parsed first.
