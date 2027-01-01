# Contributing to Osmium Engine

This repository is `hlangdev/Osmium-Engine`.

## Build

You need `hlc` (the H compiler) and a C linker (`cc`, `clang`, `gcc`, or MSVC on Windows). `glslc` or `glslangValidator` is optional for compiling Vulkan `.spv` shaders; headless tests run without it.

```bash
mkdir -p build/bin
hlc build -O2 -I tools/osmium_cli tools/osmium_cli/main.hln -o build/bin/osmium
./build/bin/osmium doctor
./build/bin/osmium verify-abi
./build/bin/osmium build
./build/bin/osmium test
```

`osmium verify-abi` checks Engine/SDK ABI layout parity. `osmium build` builds the native runtime, shaders, scene editor, sample H scripts, and baked scenes. `osmium test` runs ABI, CLI, engine, editor, and integration tests.

### Optional integrations

- `hvc` (the HV compiler) is optional and only needed to build the sandboxed HV workers (`osmium build-hv`).
- `corbel` and `verglas` are optional pure-H inputs on non-Windows builds. `osmium build` checks sibling `corbel/` and `verglas/` checkouts (or `CORBEL_DIR` and `VERGLAS_DIR`) to build the Corbel renderer (`corbel/src`) and, when `verglas/src/verglas_cbir_2d.hln` is also present, the opt-in `OSMIUM_CORBEL_VERGLAS=1` pipeline. Without them, it compiles the stubs cleanly.
- V tools are not required to build Osmium Engine, since the wired-in Verglas path uses pure H (`verglas/src/verglas_cbir_2d.hln`). You only need V if you are working on V-based tools, `verglas_pt.v`, or V bindings in the separate `hlangdev/Verglas` repository.

## License

All contributions to **Osmium Engine** (`hlangdev/Osmium-Engine`) are submitted under the [Apache License 2.0](LICENSE) (Section 5, Submission of Contributions). Starter media assets under `starter_assets/` and `samples/sandbox_2d/assets/cc0/` are CC0 1.0 Universal. By opening a pull request, you confirm your changes are original work (or properly attributed permissive-licensed code) that you have the right to submit under these terms.

Keep dependencies strictly OSI-permissive (Apache-2.0, MIT, BSD-2/3-Clause, ISC, Zlib, Unlicense, or CC0 for media assets). Do not include GPL, AGPL, proprietary, or non-commercial code.

## Pull requests

All pull request commits must carry a GitHub-verified commit signature (SSH or GPG).

Build and test your changes locally before opening a pull request; untested AI-generated diffs will be closed.

Say what changed and which of those commands you ran. Keep the change to the files that task needs. Do not add personal names, home paths, or machine names. Email addresses are okay if you are comfortable with having them in the repo forever (otherwise use a noreply address).

Commit messages should say why the change was made, in a sentence or two.

Be nice and respectful.

## Development note

Coding assistants are used for parts of this project; changes are reviewed and tested by humans.
