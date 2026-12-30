# CloudCompare Cookbook — inspect and validate point-cloud CLI workflows

<!-- ZQM-START -->
<!-- markdownlint-disable MD033 -->
<p align="center">
  <strong>ZQM Computing — Geospatial Engineering & Scientific Computing</strong><br>
  <a href="https://github.com/ZQM-Computing">ZQM Computing</a>
</p>
<!-- markdownlint-enable MD033 -->
<!-- ZQM-END -->

![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)


## Purpose and scope

A **CloudCompare cookbook** for point-cloud visualization, registration, and comparison. Patterns are drawn from the ZQM fleet's CloudCompare 2.13.2 installs on all three Windows nodes. It is intended for LiDAR and survey practitioners who inspect, align, and compare point clouds. Validate each pattern against your own data, software versions, and operating environment before adopting it.

LiDAR and survey practitioners who inspect, align, and compare point clouds.

## Status

**Status:** Active, public — first CLI-inspection pattern written. CI validates the shell contract; runtime behavior still requires a fleet run against CloudCompare 2.13.2.

**What this repository is:** CloudCompare patterns — see the table below.

**What it contributes:** Part of the ZQM Computing geospatial portfolio. The umbrella index for the series is [geospatial-cookbooks](https://github.com/ZQM-Computing/geospatial-cookbooks).

**Standing:** This repository is maintained independently. Automated checks cover only the paths and environments configured in its workflows; they do not establish production readiness or operational certification.

## Installation

See [docs/installation.md](docs/installation.md) for software setup, platform prerequisites, and verification boundaries.

## Prerequisites

- CloudCompare 2.13.2
- A sample LAS/LAZ file
- Bash for the command-line passes

## Quickstart

Pattern 01 only captures the installed CloudCompare CLI help; it does not open, transform, or export a point cloud. On a target host with CloudCompare 2.13.2 or a compatible build and Bash available, run:

```bash
bash examples/01-cli-basics/inspect-cli.sh build/cloudcompare-cli-help.txt
```

Expected output: a non-empty help/usage capture at `build/cloudcompare-cli-help.txt`. Some Windows builds may launch the GUI instead of returning CLI help; inspect the captured output on the target host before automating further operations. CI checks script contracts and Bash syntax only. Remove the generated `build/` artifact when finished; no point-cloud processing quickstart is implemented.

## Examples / Patterns

### Patterns

| # | Example | Status | What it demonstrates |
|---|---------|--------|---------------------|
| 01 | [01-cli-basics](examples/01-cli-basics/README.md) | Written; runtime check pending | Capture CloudCompare CLI help output with a bounded timeout and confirm the command-line interface responds |
| 02 | `02-registration` | Planned | Aligning clouds with ICP and manual picks |
| 03 | `03-cloud-to-cloud` | Planned | Cloud-to-cloud distance and change detection |
| 04 | `04-rasterize` | Planned | Rasterizing clouds into DEMs and hillshades |

The pattern inventory above is authoritative: planned patterns are marked **Planned** and are not presented as implemented examples. Pattern numbers are unique and reserved for future directories.

### Repository layout

```text
cloudcompare-cookbook/
├── examples/01-cli-basics/  # bounded CLI inspection script
├── tests/             # static script/documentation contracts
├── .github/workflows/ # CI
├── README.md
└── LICENSE
```

## Validation

### Validation

The configured workflow compiles tests, runs script/documentation contract checks, and validates Bash syntax. It does not install CloudCompare or prove CLI behavior on Windows. The bounded help-capture pattern still requires a run against the actual 2.13.2 executable; GNU `timeout` behavior and executable path resolution must be checked on the target Git Bash environment. No registration, cloud-to-cloud comparison, or rasterization algorithm is currently implemented.

## Coordinate reference systems and spatial semantics

### Coordinate reference systems and spatial semantics

The CLI-inspection example does not read point-cloud coordinates and establishes no CRS or units. Future LAS/LAZ workflows must inspect and preserve horizontal CRS, vertical datum, coordinate units, scale/offset, and point classification semantics. Registration and cloud-to-cloud distances are meaningful only when inputs share an appropriate coordinate frame and units; verify transformations and metadata before interpreting results.

## Data provenance and licensing

### Data provenance and licensing

Pattern 01 captures CLI help and does not consume a point-cloud dataset. Planned registration, comparison, and rasterization patterns are not implemented. For future real point-cloud examples, document source, license, acquisition date, coordinate reference system, vertical datum, processing lineage, and any sensitive infrastructure/location attributes. Repository code is MIT-licensed; CloudCompare, file formats/codecs, and external datasets retain their own terms.

## Performance and operational limits

### Performance and operational limits

No point-cloud processing benchmark is established. The current example does not measure load time, memory use, registration convergence, point-to-point distance accuracy, rasterization throughput, or large-file handling. Do not infer batch-processing suitability from a successful help response. Benchmark and validate each future operation using representative cloud size, density, noise, and hardware.

## Security

### Security

Treat point-cloud files, command arguments, paths, and output locations as untrusted. Run future batch workflows in isolated directories and avoid overwriting source data. Do not embed credentials or private file paths in scripts or logs. Review geolocation and infrastructure sensitivity before distributing point clouds or derived outputs. Current CI does not establish runtime sandboxing or data access controls.

## Relationships

### Relationships

- **Point-cloud processing:** [PDAL cookbook](https://github.com/ZQM-Computing/pdal-cookbook) covers point-cloud translation and pipeline patterns; it is an adjacent toolchain, not a dependency.
- **Database storage:** [pgPointCloud cookbook](https://github.com/ZQM-Computing/pgpointcloud-cookbook) documents point-cloud storage patterns; no automated handoff is implemented.
- **Documentation relationship:** [geospatial-cookbooks](https://github.com/ZQM-Computing/geospatial-cookbooks) indexes the series and is not a runtime dependency.

### More from this series

- [pdal-cookbook](https://github.com/ZQM-Computing/pdal-cookbook) — Point-cloud pipelines, translation, and pgPointCloud ingest
- [pgpointcloud-cookbook](https://github.com/ZQM-Computing/pgpointcloud-cookbook) — Point-cloud storage in Postgres, PDAL ingest, patch queries
- [geoserver-cookbook](https://github.com/ZQM-Computing/geoserver-cookbook) — Publishing, styling, federation, and securing OGC services

## Maintenance

### Maintenance

Maintained independently by ZQM Computing. The documented target is CloudCompare 2.13.2 on the fleet's Windows nodes; the current CI workflow runs static contracts on a self-hosted Linux runner. Recheck CLI behavior, executable paths, and timeout semantics on Windows Git Bash before adding batch operations.

### Roadmap

- Run the bounded CLI-inspection pattern against the fleet CloudCompare 2.13.2 executable and capture its actual help output.
- Verify the help timeout and executable path behavior on Windows Git Bash before relying on GNU `timeout`.
- Add point-cloud open/export, filtering, and registration patterns only after command-line flags and output files are verified on Windows.

## Contributing

A contributing guide lands with the first pattern pass. Report security issues to <zqmcomputing@gmail.com> — please do not open a public issue for those.

## License

### License

MIT — see [LICENSE](LICENSE). Third-party software and datasets retain their own terms.
