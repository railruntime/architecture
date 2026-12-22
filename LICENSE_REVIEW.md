# RailRuntime licensing

The founder approved this policy on 2026-12-22. Each repository carries its own terms. The table applies to original RailRuntime material. Preserve third-party licenses and attribution separately.

| Material | SPDX identifier | Scope |
|---|---|---|
| server | AGPL-3.0-only | Go service, web client, API description, migrations, scripts and tests |
| decoder, hub, throttle, rfid | GPL-3.0-only | Firmware and supporting code |
| protocol | Apache-2.0 | Specifications, standalone scenarios, wire definitions and schemas |
| protocol/reference | GPL-3.0-only | Executable reference implementations, examples and tests |
| hardware | CERN-OHL-W-2.0 | Design sources and associated fabrication and interface information |
| docs, architecture, railruntime, .github and general documentation across repositories | CC-BY-SA-4.0 | Guides, READMEs, roadmaps, community text and review templates |
| branding/assets | Reserved | See the [brand policy](https://github.com/railruntime/branding/blob/main/BRAND_USAGE.md) |

Version 3 only applies to both GNU licenses. Treat protocol specifications and manufacturing information according to their scope even when written in Markdown. Mark reusable code samples with the applicable code license. Record rights for datasets, generated bindings and externally sourced material before publishing them. The name and logo do not confer certification or endorsement.

## Firmware distribution

1. Pin the chip, SDK revision, radio components, toolchain and build configuration. Inventory the objects actually linked, including precompiled archives.
2. Record each component's source location, redistribution terms, notices and available corresponding source. Check the [ESP-IDF licensing guidance](https://docs.espressif.com/projects/esp-idf/en/stable/esp32/COPYRIGHT.html) and the licenses at the exact revisions used.
3. Resolve any missing source or incompatible terms before distributing the combined binary. Do not assume a system library exclusion or linking exception. No RailRuntime exception has been approved.
4. Package the matching source, modifications, build scripts and notices. Check GPLv3 section 6 for installation information required when conveying a User Product.

No firmware build has been audited. See [GPLv3](https://www.gnu.org/licenses/gpl-3.0.html) for the complete terms.

## Release review

Keep license texts with distributed copies. For the server, check [distribution notes](https://github.com/railruntime/server/blob/main/docs/licensing.md). For hardware, make the covered design source available to recipients in editable form and document interfaces to other modules. A release of a product needs its own review of the actual parts, dependencies and notices.
