# Changelog

## Unreleased

### Added

- Add CONTRIBUTING.md (2026-12-02, `86d6c4a`)
- Add SECURITY.md (2026-12-02, `c25975c`)
- Add docs directory (2026-12-02, `6aeb70b`)
- Add CHANGELOG.md (2026-12-02, `6f422ea`)
- Add MOUNTLIST(38) + mountlist() -> Vec<MountInfo> (proc/mounts analogue) (2026-11-27, `a0cb3ee`)
- Add STATFS(37) nr + statfs(path) -> (kind, node_count) wrapper (2026-11-27, `e503d83`)
- Add spawn_args for argv-carrying SPAWN (2026-11-26, `fa18583`)
- Add PROCINFO syscall wrapper (2026-11-26, `ac2b323`)
- Add MEMINFO syscall wrapper (2026-11-26, `43ea922`)
- Add pipe/dup/kill/mount syscall wrappers (2026-11-25, `d6662e9`)
- Add fork/exec syscall wrappers to sigma-sys (2026-11-25, `b9e2367`)
- Implement spawn/wait syscall wrappers for the real kernel ABI (2026-11-25, `908b9f6`)
- Add munmap syscall wrapper (2026-11-25, `eeb94f3`)
- Add brk/mmap syscall wrappers (2026-11-25, `dcdf2ed`)
- Implement sigma-sys (2026-11-25, `eef874c`)

### Fixed

- mutex poison recovery via into_inner (2026-12-08, `c7c04bb`)
- add shebang and exec bit to tools-sigmaos.sh (2026-11-29, `94056ed`)

### Changed

- Update AGENTS.md with standard format (2026-11-29, `07cb4f3`)
- Update COMPONENT.toml with detailed metadata (2026-11-29, `99d57ef`)
- dmesg() wrapper + DMESG nr + DMESG_CAP (2026-11-27, `ea524e6`)
- wait_any() — WAIT(u64::MAX) any-child semantics (2026-11-27, `ea29178`)
- implement exec(2) — packed argv/envp descriptor ABI (2026-11-27, `0e24093`)
- spawn_args stderr_fd param (SPAWN arg6) (2026-11-26, `f53384f`)
- spawn_args stdin_fd param (SPAWN arg5) (2026-11-26, `60661cd`)
- spawn_args stdout_fd param (SPAWN arg4) (2026-11-26, `9ecb636`)
- NPROC_SLOTS 4 -> 8 to match kernel NPROCS (2026-11-26, `1ed40b6`)
- chdir/getcwd wrappers over nr 34/35 (2026-11-26, `c048ca2`)
- FileStat type + stat() wrapper over the STAT syscall (2026-11-26, `f93a6cb`)
- mkdir/unlink/remove_dir syscall wrappers (nr 31-33) (2026-11-26, `73c6802`)
- spawn_args carries envp in the SPAWN descriptor (2026-11-26, `21a2d5b`)
- Clean sigma-sys clippy warnings (2026-11-25, `6d582a4`)
- :listdir wrapper for nr::LISTDIR (2026-11-25, `b4f3ac0`)
