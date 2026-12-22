### EU Security & Compliance Tooling

Building privacy-first, client-side developer tools for the **EU Cyber Resilience Act (Regulation (EU) 2024/2847)** and software supply-chain transparency.

#### Current Focus
- **[CRAComply](https://github.com/Chausillo/cracomply)** — Client-side EU CRA readiness workspace ([live app](https://cracomply.pages.dev/)). Parses 10 dependency manifest and SBOM formats locally in the browser, exports CycloneDX 1.6, cross-references OSV.dev & CISA KEV (Article 14), and includes 31 multilingual guides across 6 EU languages.

#### Standards & Formats
`CycloneDX 1.6` · `SPDX 2.3` · `OpenVEX v0.2` · `CISA KEV` · `OSV.dev` · `BSI TR-03183-2`

#### Principles
- **Local-first by default:** source code and manifests stay in the browser unless external lookups are explicitly enabled.
- **Explicit coverage over false greens:** unpinned ranges and skipped checks are reported honestly instead of hidden behind synthetic scores.
- **Security & disclosure:** see [`SECURITY.md`](https://github.com/Chausillo/cracomply/blob/main/SECURITY.md).
