# Security

Only supported branch is `main`. There is no security bounty.

Report a vulnerability, memory safety issue, or parser crash in **Osmium Engine** through [GitHub private vulnerability reporting](https://github.com/hlangdev/Osmium-Engine/security/advisories/new). Do not open a public issue for a vulnerability. Include reproduction steps, target platform/backend (`Vulkan` or `Direct3D 11`), OS version, and minimal sample input if applicable.

In-scope components include the native H engine runtime (`native/h_engine/`, `libosmium_core`, `osmium_player`, `osmium_agent_runner`, `osmium_installer_stub`), the pure-H CLI and scene editor (`tools/osmium_cli/`, `tools/osmium_editor/`), and binary asset and scene loaders (`.oscene`, `.omesh`, `.glb`, `.oworld`, `.oatlas`, `.ovox`).

External dependencies (`hllibs` and Khronos Vulkan loaders/drivers) follow their upstream security advisories.

A crash or bug in a non-sensitive game, sample, or build is a normal bug. Use a public issue for that.
