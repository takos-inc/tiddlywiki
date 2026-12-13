# TiddlyWiki (Takosumi / Takoform Edge)

A self-contained, non-linear personal web notebook and knowledge base built from TiddlyWiki5 with Markdown, syntax highlighting, and automatic browser localStorage persistence.

This repository packages the upstream [TiddlyWiki/TiddlyWiki5](https://github.com/TiddlyWiki/TiddlyWiki5) client-side web application built from source for one-click deployment on **Takosumi** and **Takoform Edge** using a **static-only `WorkerVersion`** (`handlers = []`, zero Worker code bundles, zero WfP scripts).

## Upstream Attribution & License

- **Upstream project**: [TiddlyWiki/TiddlyWiki5](https://github.com/TiddlyWiki/TiddlyWiki5)
- **Upstream author**: Jeremy Ruston and UnaMesa Association
- **License**: `BSD-3-Clause` (see the upstream `LICENSE` file in this repository)

## Deployment Architecture

The OpenTofu module under [`deploy/takoform-edge-v1/`](deploy/takoform-edge-v1/) provisions a pure static-asset Edge Worker using `registry.opentofu.org/takos-inc/edge` (`v1.0.1`):

- `edge_module_worker.app`
- `edge_static_asset_bundle.assets` (immutable `StaticAssetBundle/1.0.0` pinned by Git commit SHA and SHA-256 digest)
- `edge_worker_version.app` (`handlers = []`, `run_worker_first = false`, `not_found_handling = "single_page_application"`, zero Worker scripts)
- `edge_worker_deployment.app` (`weight = 10000`)
- `edge_worker_endpoint.app`

## Build Notes

Built from upstream TiddlyWiki5 source (`node ./tiddlywiki.js <edition> --build index`) using the official built-in `tiddlywiki/browser-storage` (enabled by default), `tiddlywiki/markdown`, and `tiddlywiki/highlight` plugins into a single self-contained `index.html`.

## Validation

```sh
cd deploy/takoform-edge-v1
tofu init -backend=false
tofu validate
```
