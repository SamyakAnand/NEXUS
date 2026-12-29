# Third-party notices and license inventory

The repository's own source code is licensed under MIT; see [LICENSE](LICENSE). That license does **not** replace or change the licenses of third-party dependencies.

This inventory was prepared from the dependency lockfiles and package license metadata during the open-source readiness review. It is a practical notice, not legal advice or a substitute for each dependency's full license text. Keep the original license files and copyright notices from dependency distributions when packaging or redistributing the application.

## Dependencies with additional notice or compliance obligations

| Dependency | License reported | Notes |
|---|---|---|
| `@img/sharp-libvips-*` | LGPL-3.0-or-later components (with other bundled licenses) | The libvips distribution contains LGPL-licensed libraries. Preserve upstream notices and review LGPL requirements for distributed binaries. |
| `@img/sharp-wasm32` | Apache-2.0 AND LGPL-3.0-or-later AND MIT | Its package notice lists LGPL components including libvips and related libraries. |
| `caniuse-lite` | CC-BY-4.0 | Preserve required attribution when redistributing. |
| `victory-vendor` | MIT AND ISC | Contains vendored dependencies; retain both license notices. |
| `webgl-constants` | MIT | The published package omits its license metadata field, but its included upstream LICENSE file states MIT. |
| `psycopg`, `psycopg-binary` | LGPL-3.0-only | Preserve the LGPL license and notices when distributing these packages. |
| `certifi` | MPL-2.0 | Preserve notices; MPL obligations apply if MPL-covered files are modified and distributed. |
| `meteorjson` | MPL-2.0 AND (Apache-2.0 OR MIT) | Retain the relevant upstream notices and license texts. |

## Before distributing binaries or hosted bundles

1. Include the relevant third-party license texts and copyright notices in the release or distribution.
2. Review LGPL obligations for any Sharp/libvips or Psycopg components included in distributed binaries.
3. Preserve CC-BY attribution for caniuse-lite.
4. Do not assume the repository's MIT license automatically covers any dependency.

## Metadata follow-up

Some package registries omit license metadata even where the source distribution contains a license file. Confirm the exact published artifact and its included license before redistribution rather than inferring a license from the package name alone.
