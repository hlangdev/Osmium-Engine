# Changelog

All notable changes to Osmium Engine are recorded in this file.

## [Unreleased]

### Added
- Wired opt-in Corbel backend selection into `Osmium-Engine` (`--backend corbel-sw | corbel-amdgpu` and `--renderer` alias in `osmium_player`) via `native/h_engine/corbel_renderer.hln`, with `hv_gate` frame-budget checks, repeat-wrapped RGBA8 texture sampling, heightfield terrain rendering, near-plane clipping, and float-scaled bitmap HUD text spacing.
- Added freestanding `native/h_engine/corbel_stub.hln` and `CORBEL_DIR` / `../corbel/src` detection in `tools/osmium_cli/builder.hln` so standalone and Windows builds continue compiling without a sibling `corbel` checkout.
- Added opt-in Verglas 2D HDR Corbel IR compute pipeline adapter (`native/h_engine/corbel_verglas_hdr.hln` + `corbel_verglas_stub.hln`) and `VERGLAS_DIR` / `../verglas/src` detection in `tools/osmium_cli/builder.hln`, wiring `depth_dilate_2d`, `temporal_2d`, `sharpen_2d`, and `framegen_2d` with `hv_gate` checks, `OSMIUM_CORBEL_VERGLAS=1` activation inside `eng_render_world_3d_corbel` prior to UI rendering, exact sRGB EOTF/OETF conversion via Corbel's `exp2`/`log2` `f32_pow_nonneg`, and `osmium_h_corbel_raw_buffers`.
- Added `osmium_h_phys3d_set_constraint_limits` export in `native/h_engine/physics_3d.hln` to register cone, twist, and signed hinge angular limits directly on solver constraints.
- Added `pccd_q_conj`, `pccd_closest_pts_seg`, `pccd_sweep_sphere_obb`, `pccd_sweep_capsule_capsule`, and `pccd_step_time_scaled_body` to `native/h_engine/physics_ccd.hln`.
- Added `@[nogc]` articulated limb solver `VcLimbRig` / `VcLimbChain` (`vc_limb_rig_init`, `vc_limb_chain_setup`, `vc_limb_rig_rescale_dt`, `vc_limb_rig_apply_impulse`, `vc_limb_solve_node_env`, `vc_limb_rig_step`) to `native/h_engine/verlet_constraints.hln`.
- Added regression coverage for mesh BVH manifolds, constraint inertia and angular limits, oblique rotational swept CCD, ragdoll joint settling, OBB/capsule sweeps, and slow-mo Verlet limb rescaling in `tests/physics_3d_test.hln`, `tests/h_engine_test.hln`, `tests/physics_ext_test.hln`, and `tests/ui_font_verlet_test.hln`.

### Changed
- Upgraded `native/h_engine/physics_3d.hln` with multi-point BVH mesh narrowphase manifolds (`osm_p3d_col_body_mesh_tri`, `osm_p3d_mesh_emit_manifold`) for boxes, convex hulls, capsules, and spheres, closed-form symmetric 3x3 effective mass constraint velocity/positional solvers (`osm_p3d_build_point_k`, `osm_p3d_build_rot_k`), rotational surface velocity and spin transfer in `osm_p3d_swept_ccd_step`, and adaptive `2..4` substeps with principal-axis gyroscopic torque in `osmium_h_phys3d_step`.
- Updated `native/h_engine/ragdoll_3d.hln` to register anatomical cone, hinge, and twist limits via `osmium_h_phys3d_set_constraint_limits` across all 12 ragdoll joints while lowering external 60 Hz penalty spring gains in `osm_rag_enforce_joint_limits`.

### Fixed
- Linked `kernel32.lib`, `legacy_stdio_definitions.lib`, and `libcmt.lib` explicitly in MSVC `cl.exe` invocations for `osmium_core.dll` and Windows native executables (`ws2_32.lib` also added for `osmium_installer_stub.exe`) in `tools/osmium_cli/builder.hln`.
- Fixed `nt_remove_all` in `tests/native_tests.hln` to use platform-specific `struct dirent.d_name` offsets (`24` FreeBSD, `21` macOS, `19` Linux) instead of hardcoded `19`, preventing unbounded recursive traversal on FreeBSD, and guarded against empty path/entry strings.
- Initialized all worker slot locks and metadata before spawning worker threads in `osm_js_init_platform` (`native/h_engine/job_system.hln`) to avoid a race with peer work-stealing during startup.
- Added `timeout-minutes: 45` to the `build-freebsd-x86_64` job in `.github/workflows/release.yml`.

## [0.1.16] - 2026-12-26

### Added
- Optional **Jolt Physics 3D** backend (`libosmium_jolt` / `osmium_jolt.dll`) built from vendored Jolt Physics `v5.7.0` (MIT, `third_party/jolt_physics/`), with pure-H `physics_3d` kept as the default fallback.
- Selectable runtime physics backend via `OsmiumViewportDesc.reserved[1]` (`0`=default/env, `1`=builtin, `2`=jolt, `3`=auto), `OSMIUM_PHYSICS`, `--physics builtin|jolt|auto` in `osmium_player` and `osmium_agent_runner`, optional `"physics_backend"` scene manifest field, `osmium_engine_physics_backend_name`, and SDK helpers `physics_backend_*`.
- Windows PowerShell installer (`scripts/install.ps1`) and updated `README.md` install instructions for `curl`, PowerShell, and Homebrew (`hlangdev/hlang/osmium-engine`).
- New regression test suites: `tests/jolt_physics_3d_test.hln`, `tests/verglas_standalone_test.hln`, `tests/editor_tools_test.hln`, and dual-backend parity coverage (`test_jolt_selectable_backend_parity`) in `tests/physics_3d_test.hln`.

### Changed
- Bumped CLI, Windows installer, and release workflow version defaults from `0.0.14` to `0.1.16`.
- Refactored `osmium_h_mesh_load_glb` in `native/h_engine/mesh_3d.hln` into focused helper functions while keeping existing GLB loading behavior.
- Expanded `osmium verify-abi` to check all 115 shared `Osmium*`/`Eng*` structs, 291 vtable fields (2320 bytes), `abi_version`, camera/audio/gamepad enums.
- Updated `.github/workflows/release.yml` to check out `hllibs v0.5.3` and inspect `libosmium_jolt.so` in FreeBSD builds.
- Added `$ORIGIN` / `@loader_path` `RUNPATH` entries on `libosmium_core.so` and `osmium_editor` and improved `osmium test` coverage to include previously omitted suites.

### Fixed
- Fixed Jolt bridge supporting-volume sign, atomic layer collision slots, joint/body destruction guards, refcounted group filters, `Static->Dynamic/Kinematic` guard, heightfield/hull/mesh bounds checks, hinge axis orthonormalization, locking `GetBodyInterface()` usage, sensor skip in response estimation, and `extern "C"` exception boundaries.
- Fixed Vulkan renderer terrain TLAS registration, terrain index alignment when `heights == nil`, BLAS invalidation on mesh updates, HW BLAS cleanup on ID reuse, `vkpt_sync_blas_gpu` wait race, discrete GPU selection, and mid-pass `vkctx_device_wait_idle` stalls in `vk_renderer_2d.hln`.
- Fixed `hal_audio` backend reporting (`pulseaudio`/`alsa`/`wasapi`/`winmm`/`headless`), atomic decoder caching and bounds checks in `audio_codecs.hln`, OOM rollback in `army_sim.hln`, BVH/`safe_dt`/sleep guards in `physics_3d.hln`, and math/overflow issues in standalone Verglas modules (`verglas_pacing.hln`, `verglas_cut_detect.hln`, `verglas_denoise.hln`, `verglas_masks.hln`, `verglas_optflow.hln`).
- Fixed `engine.hln` motion-vector ID tag and removed fake gradient fallback in `eng_api_capture_viewport_png`, fixed `osmium_sdk.hln` `cam3d_*`/`pad_*` enums and struct layout sync, and fixed gamepad button indices in `samples/sandbox_2d/scripts/game_script.hln`.
- Fixed `viewport_canvas.hln` rotated box culling/shading and PNG encoding, `editor_app.hln` theme index mapping and command-stack dirty tracking, `builder.hln` scene merge and Jolt cache invalidation, and `release_gate.hln` `file:///` path bypass and symlink loop handling.

### Known Limits
- Jolt `raycast` skips sensor bodies.
- `OsmiumLayers` 16-bit layer slots alias beyond 8,192 unique `(layer, mask)` pairs to slot `1u`.
- `jolt_physics_3d.hln` uses `LoadLibraryA` on Windows.
- `third_party/jolt_physics/` has no `.git` metadata, so the upstream commit SHA in `THIRD_PARTY_LICENSES.md` is not locally verified.
