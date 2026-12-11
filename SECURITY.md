# Security policy

## Reporting a vulnerability

Report it privately through [GitHub's private vulnerability reporting](https://github.com/Kukutx/Heimdall/security/advisories/new), not in a public issue or pull request. Please include:

- the commit you tested and how you booted it (QEMU command line or `make` target);
- the steps or the ring-3 program that shows the problem;
- what it allows, for example a user task reading another address space, writing kernel memory, or bringing the kernel down.

This is a personally maintained project. Reports are acknowledged as soon as possible, without a guaranteed response time. With your permission, the fix credits you.

## Scope

In scope: isolation between ring-3 tasks and the kernel (paging, W^X, guard pages, system calls, IPC), ELF and boot-protocol validation, and the storage, VFS and network codecs.

## Supported versions

Only the latest commit on `master` is maintained.
