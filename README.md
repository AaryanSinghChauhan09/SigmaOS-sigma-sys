# SigmaOS-sigma-sys

SigmaOS syscall ABI & userspace interface — a `no_std` userspace shim
that standardizes memory, IPC, and I/O across SigmaOS components.

- Safe wrappers over the kernel syscall ABI (`sigma_kernel::syscall`)
- The raw `syscall` instruction is isolated in `arch` behind the
  `x86_64` feature; on host builds a pluggable `Syscall` impl keeps
  the API fully testable
- `#![no_std]` + `#![deny(unsafe_code)]`; errno-style `SysResult`
  returns

## Build & Test

```sh
cargo test --offline --lib
```

## See Also

Related SigmaOS **Core System** repositories:

- [SigmaOS-sigma-kernel](https://github.com/AaryanSinghChauhan09/SigmaOS-sigma-kernel) — SigmaOS microkernel / x86_64 kernel
- [SigmaOS-sigma-sh](https://github.com/AaryanSinghChauhan09/SigmaOS-sigma-sh) — SigmaOS interactive userspace shell
- [SigmaOS-initramfs](https://github.com/AaryanSinghChauhan09/SigmaOS-initramfs) — SigmaOS initramfs builder & hook planner
- [SigmaOS-sigma-bootloader](https://github.com/AaryanSinghChauhan09/SigmaOS-sigma-bootloader) — SigmaOS bootloader
- [SigmaOS-installer](https://github.com/AaryanSinghChauhan09/SigmaOS-installer) — SigmaOS system installer
- [SigmaOS-ISO](https://github.com/AaryanSinghChauhan09/SigmaOS-ISO) — SigmaOS live & installable ISO builder
