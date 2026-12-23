### EU Security & Compliance Tooling

Building privacy-first, client-side developer tools for the **EU Cyber Resilience Act (Regulation (EU) 2024/2847)** and software supply-chain transparency.

#### Open-Source Projects
- **[cracomply](https://github.com/cracomply-eu/cracomply)** — Client-side EU CRA readiness workspace ([live app](https://cracomply.pages.dev/)). Parses 10 dependency manifest and SBOM formats locally in the browser, exports CycloneDX 1.6, cross-references OSV.dev & CISA KEV (Article 14), and includes 31 multilingual guides across 6 EU languages.
- **[sbom-cra-lint](https://github.com/cracomply-eu/sbom-cra-lint)** — Zero-dependency Python CLI that audits CycloneDX (1.4–1.6) and SPDX (2.2–2.3) JSON SBOMs against EU CRA and BSI TR-03183-2 data-completeness checks.
- **[cra-deadlines-ics](https://github.com/cracomply-eu/cra-deadlines-ics)** — Zero-dependency RFC 5545 (`.ics`) calendar generator for EU CRA statutory milestones (2024–2027) and Article 14 ENISA incident timelines (24h / 72h / 14d).

#### Standards & Formats
`CycloneDX 1.6` · `SPDX 2.3` · `OpenVEX v0.2` · `CISA KEV` · `OSV.dev` · `BSI TR-03183-2`

#### Principles
- **Local-first by default:** source code and manifests stay in the browser unless external lookups are explicitly enabled.
- **Explicit coverage over false greens:** unpinned ranges and skipped checks are reported honestly instead of hidden behind synthetic scores.
- **Security & disclosure:** see [`SECURITY.md`](https://github.com/cracomply-eu/cracomply/blob/main/SECURITY.md).
