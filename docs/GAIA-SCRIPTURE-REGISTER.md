# GAIA Scripture Register — Nexus Mesh & Adjacent Work

Registry status: source catalog initialized; full source ingestion is incomplete where the browser tab could not be read. A title or URL is not evidence that an application's source code has been imported or executed.

## Canonical repository context

Repository: `machackabook/Cryptics-Hyper-Terminal-OS`

Baseline source branch: `feature/nexus-chromebook-ssh-mesh-alpha-v1`

Integration branch: `feature/nexus-gaia-scripture-integration-20261227`

### Retrieved and content-hashed sources

| Artifact | Ref | SHA-1 blob identifier | Finding |
|---|---|---|---|
| `docs/NEXUS-SSH-ALPHA-OPERATIONS.md` | feature/nexus-chromebook-ssh-mesh-alpha-v1 | `68dafe76e909c77fd9be2fd319925519809f3030` | Operator-controlled Chromebook ↔ A15 SSH/ADB runbook; no automatic daemon or public tunnel. |
| `scripts/nexus-mesh.sh` | feature/nexus-chromebook-ssh-mesh-alpha-v1 | `3706fe100d3dc3203ccd6f745a793955a2a57783` | Phone/controller commands, Ed25519 SSH, private IPv4 validation, optional read-only SSHFS/SCP, optional wireless ADB. |
| `tests/nexus-alpha-mesh.test.mjs` | feature/nexus-chromebook-ssh-mesh-alpha-v1 | `c26833015e4f1c56948d60e1af54184aa85a2f90` | Tests alpha-fabric math and virtual-path traversal rejection; does not test live SSH/ADB. |
| `package.json` | feature/nexus-chromebook-ssh-mesh-alpha-v1 | `8cf211e1ee86ab235156040fe69ede5f0a31707e` | npm application dependencies; no `package-lock.json` was present at inspection time. |
| `README.md` | feature/nexus-chromebook-ssh-mesh-alpha-v1 | `eacfafedf603c88f4055d292decc497ad3b41b7f` | Describes the browser SPA and explicitly distinguishes draft mesh code from a live authenticated gateway. |

The identifiers above are Git blob SHA-1 values returned by GitHub, not SHA-256 security attestations. Use the GitHub object/commit history for provenance and generate SHA-256 checksums when exporting files to a device.

## Adjacent browser-tab catalog

These entries preserve the titles and URLs surfaced by the operator's open browser tabs. The browser connector could not read the Google AI Studio page contents in this session, so these remain **metadata-only references** until their source exports are supplied or the pages become readable.

| Source | URL | Ingestion status |
|---|---|---|
| TerraSphere 3D — Global Geonav | https://aistudio.google.com/apps/f15690f0-1ac3-4b5d-a578-2d968725fae5?showAssistant=true&showPreview=true | Metadata cataloged; source/code not retrieved. |
| Nexus Forensic Lineage & IRDat | https://aistudio.google.com/apps/fbce6739-4bea-41b5-b63c-0607f11ca8dc?showAssistant=true&showCode=true | Metadata cataloged; source/code not retrieved. |
| Sovereign Seal — DragoniOS Sec | https://aistudio.google.com/apps/a0c1bdf0-f983-46da-9371-7fd8f15fa98c?showAssistant=true&showPreview=true | Metadata cataloged; source/code not retrieved. |
| Chat serialization / accessibility developer-console concept | Browser tab title and operator-provided search context | Concept cataloged; no source repository or executable implementation retrieved. |
| Polyglot chat-history / xAI SDK sample | Operator-provided code snippet | Example cataloged; not adopted as production code. |

## Integration notes and security boundaries

1. **TerraSphere:** candidate geospatial visualization/application. No coordinates, telemetry, or map-provider credentials were ingested.
2. **Nexus Forensic Lineage & IRDat:** candidate provenance and incident-record application. Integrate only through explicit export/import, content hashes, source attribution, and access controls.
3. **Sovereign Seal:** candidate security/identity interface. Do not treat its UI as proof of device identity, signature validation, or cryptographic enforcement until source and runtime tests pass.
4. **Polyglot chat memory:** provider API keys do not grant universal access to prior chat transcripts. Each provider's history must be exported or accessed through its supported, user-authorized API/connector. Store provider, account scope, conversation/source ID, timestamps, content hash, consent scope, and retrieval receipt. Never harvest browser cookies, session tokens, hidden app state, or API keys.
5. **Memory bridge:** append attributed source excerpts, hashes, and verification receipts. Do not silently mirror all raw chat contents. Keep the default memory share scope private; provider sharing requires explicit authorization.
6. **Live fetch beacon:** use a signed request envelope with a nonce, timestamp, request ID, content hash, and bounded response; reject replayed/stale requests. A ping/ACK proves only that the endpoint responded, not that the source is authentic or the content is complete.
7. **ADAM:** Observe → Propose → Validate → Promote. A source can be cataloged before it is trusted; runtime and production claims require separate evidence.

## Next ingestion gate

For each Google AI Studio project, export the source code/archive from its owner-controlled workspace and add it to a review branch. Inventory dependencies, permissions, network destinations, secrets handling, and data flows before integration. Preserve the original source and add an independently reviewed adapter rather than merging opaque generated code directly into the launcher.
