# Notes for agents

Heimdall is a teaching and research kernel for x86-64 in Rust. `docs/architecture.md` describes the current design and its limits; keep it in step with the code in the same commit.

- `make test` runs the host tests of the library crates, `make smoke` boots the kernel in QEMU, `make disk-smoke` checks the disk path on a throwaway image. The two boots need Linux with GRUB, xorriso, mtools and QEMU, as the workflow `rust-verification.yml` installs them.
- Before a pull request: `make test`, `cargo test --release` and `make smoke`; also `make disk-smoke` when storage or the file system changed. CI treats warnings as errors, on stable Rust and on Rust 1.85, the oldest version supported.
- A new boot stage prints its own marker, and `make smoke` in the `Makefile` requires it.
- Hardware access and `unsafe` belong in `kernel/`. The library crates have none; keep it that way, so that their logic stays testable on the host.
- Never boot the disk-test ISO on real hardware: it writes to the disk. Do not weaken the check of the image's last sector, which guards that write.
- Everything in this repository is in English. State what was tested and where: QEMU is not real hardware.
