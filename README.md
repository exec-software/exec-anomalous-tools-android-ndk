# Android x86-64 checks

Use a Linux x86-64 host with the [Anomalous build prerequisites](https://github.com/exec-software/exec-anomalous/blob/bf6f6efb24af3ba1030d6426e3b54ba278bbeab0/readme.md),
Python 3.11 or newer, GNU binutils and an [Android NDK](https://developer.android.com/ndk/guides/other_build_systems)
that ships the x86-64 API 35 compiler. Run from the repository root.
The recorded build used NDK `30.0.16248370`. An ordinary Anomalous build
needs no Android SDK.

```sh
export ANDROID_NDK_HOME="$HOME/Android/Sdk/ndk/30.0.16248370"
./djinn run -- android-ndk-guest-smoke
./djinn run -- android-ndk-inspect
```

## What runs in Anomalous

The first command builds a private copy under `build/android-ndk-guest/`.
It uses NDK Clang for the entry assembly and
[startup C code](https://github.com/exec-software/exec-anomalous-vessels-linux-client/blob/main/src/android_startup.c).
A successful boot requires the startup checks, a real syscall, handoff
to the Rust editor and a match with the native application baseline.
It boots QEMU at 96 and 320 MiB and separately verifies the displayed
editor strip. Each run leaves a new evidence directory with its compiler
identity, hashes, ELF files, disassembly, serial logs and framebuffer.
The temporary build tree is removed on exit.

This is a freestanding, statically linked test using the existing Linux
record devices. The dynamic program below does not run in this guest.

## Inspect a real Android program

The second command builds [hello.c](hello.c) as a normal PIE and checks
its identity, interpreter, dependencies and layout. It also builds or
edits invalid examples that must be rejected. With no runtime directory
it prints an explicit skip for the four-image process test.

To run both host checks, provide matching x86-64 files named `linker64`,
`libc.so` and `libdl.so` from one trusted Android runtime. The NDK's
link-time stubs cannot substitute for these runtime files. For example,
use a disposable Android 16 API 36 x86-64 emulator you control and select
its serial explicitly. Adjust the serial to match that emulator.

```sh
serial=emulator-5554
export ANOMALOUS_ANDROID_RUNTIME="$(mktemp -d)"
runtime=/apex/com.android.runtime
adb -s "$serial" pull "$runtime/bin/linker64" "$ANOMALOUS_ANDROID_RUNTIME/"
adb -s "$serial" pull "$runtime/lib64/bionic/libc.so" "$ANOMALOUS_ANDROID_RUNTIME/"
adb -s "$serial" pull "$runtime/lib64/bionic/libdl.so" "$ANOMALOUS_ANDROID_RUNTIME/"
./djinn run -- android-ndk-inspect
```

The four ELF files share one 512 MiB input budget. The test independently
reconstructs all LOAD ranges, checks the copied
and zeroed bytes, checks the initial stack and rejects swapped or modified
inputs. It reads no device automatically. Keep runtime binaries and
reports outside version control.

## Save a plan for review

```sh
work="$(mktemp -d)"
cc="$ANDROID_NDK_HOME/toolchains/llvm/prebuilt/linux-x86_64/bin/x86_64-linux-android35-clang"
"$cc" -Os -fPIE -pie tools/android-ndk/hello.c -o "$work/anomalous-hello"
cargo xtask android-image-inspect "$work/anomalous-hello"
printf '0123456789abcdef' > "$work/fixture-16"
cargo xtask android-process-inspect "$work/anomalous-hello" \
    "$ANOMALOUS_ANDROID_RUNTIME/linker64" "$ANOMALOUS_ANDROID_RUNTIME/libc.so" \
    "$ANOMALOUS_ANDROID_RUNTIME/libdl.so" "$work/fixture-16" "$work/plan"
python3 -m json.tool "$work/plan/report.json"
```

The 16 bytes are deterministic test data. Never use them as real entropy.
The process command also writes `stack.bin`. It refuses an existing
output directory. Each nested ELF report uses the shared Linux layout
schema. At the top level `executed` and `admitted` are both false.
The Android identity, ordered dependencies and input hashes are review
evidence only. See [ADR 0212](https://github.com/exec-software/exec-anomalous/blob/bf6f6efb24af3ba1030d6426e3b54ba278bbeab0/docs/adr/0212-start-android-with-the-native-ndk.md)
for the accepted profile and [the reference run](https://github.com/exec-software/exec-anomalous/blob/bf6f6efb24af3ba1030d6426e3b54ba278bbeab0/notebook/Development/2026-12-25%20Android%20NDK%20Log.md)
for the comparison with the stock emulator.

## Boot the Android 16 linker in Anomalous

The optional guest test uses the API 35 command built above and only
`linker64` from the runtime directory. It requires the two exact
[measured inputs](https://github.com/exec-software/exec-anomalous/blob/bf6f6efb24af3ba1030d6426e3b54ba278bbeab0/notebook/Development/2026-12-25%20Android%20NDK%20Log.md)
from NDK `30.0.16248370` and Android 16 Google APIs x86-64 revision 7.
Other SDK revisions may produce different bytes. A digest mismatch stops
the build. The test never searches the host for a replacement.

```sh
export ANOMALOUS_ANDROID_PROGRAM="$work/anomalous-hello"
./djinn run -- android-linker-smoke
cargo xtask verify-android-linker-transcript build/qemu_android_linker_96M.log
cargo xtask verify-android-linker-transcript build/qemu_android_linker_320M.log
```

The smoke target inspects the normal image, builds the dedicated image
and supplies `build/android-linker/source.bin` through QEMU's `fw_cfg`.
Use `./djinn run -- android-linker-image` to build just the image and its inputs.
The disk image alone lacks the program and interpreter. Keep the local
`build/android-linker/` directory for the verification commands. They
reconstruct the launch from retained files without access to the SDK.

Each boot runs twenty-one launches of the same interpreter. The smoke test
uses QEMU TCG with `-cpu Nehalem,+rdrand` and allows ten minutes
per boot. A custom VM must expose RDRAND. If the instruction is
unavailable or its retry limit is reached, the eighth launch fails
with `android_entropy_unavailable` before writing to the caller.

| Launch | Successful returns | Unanswered request |
| --- | --- | --- |
| First | None | `arch_prctl(ARCH_SET_FS)` |
| Second | Thread pointer installed | `getpid` |
| Third | Thread pointer installed, `getpid` and `gettid` both return 1 | `mmap` for 12 KiB |
| Fourth | Same first three returns, then `mmap` returns `0x100000000` | `set_tid_address(0x6019d098)` |
| Fifth | Same first four returns, then `set_tid_address` returns 1 | Second `gettid` |
| Sixth | Same first five returns, then the second `gettid` returns 1 | `faccessat(AT_FDCWD, "/dev/urandom", R_OK)` |
| Seventh | Same first six returns, then the access check returns 0 | `getrandom(buf, 40, GRND_NONBLOCK)` |
| Eighth | Same first seven returns, then `getrandom` returns 40 | Private anonymous read/write `mmap` for 1,104 bytes |
| Ninth | Same first eight returns, then `mmap` returns `0x140000000` | `prctl` to name the mapping `arc4random data` |
| Tenth | Same first nine returns, then `prctl` returns 0 | `sched_getscheduler(0)` |
| Eleventh | Same first ten returns, then `sched_getscheduler(0)` returns 0 | Private anonymous read/write `mmap` for 49,152 bytes |
| Twelfth | Same first eleven returns, then `mmap` returns `0x180000000` | `mprotect(0x180000000, 16384, PROT_NONE)` |
| Thirteenth | Same first twelve returns, then the four-page guard takes effect and `mprotect` returns 0 | `sigaltstack(0x7fff0000e930, NULL)` |
| Fourteenth | Same first thirteen returns, then `sigaltstack` returns 0 | `prctl` to name the 32 KiB suffix `thread signal stack` |
| Fifteenth | Same first fourteen returns, then the stack naming call returns 0 | `mprotect(0x60180000, 40960, PROT_READ)` for the linker's RELRO range |
| Sixteenth | Same first fifteen returns, then the ten RELRO pages become read-only and `mprotect` returns 0 | `prctl` to name the 112 KiB zero-fill range `.bss` |
| Seventeenth | Same first sixteen returns, then Bionic names the 112 KiB range `.bss` | `mprotect(0x60198000, 16384, PROT_READ)` for the linker's libc globals |
| Eighteenth | Same first seventeen returns, then three calls change the protection of the same 16 KiB to read-only, writable and read-only again | `gettid()` |
| Nineteenth | Same first twenty returns, then both `gettid()` calls return the registered ID | `mmap(NULL, 4096, 3, 0x22, -1, 0)` |
| Twentieth | Same first twenty-two returns, then the allocator receives one page at `0x1c0000000` | `prctl(PR_SET_VMA, PR_SET_VMA_ANON_NAME, 0x1c0000000, 4096, "bionic_alloc_small_objects")` |
| Twenty-first | Same first 23 returns, then the allocator name is installed | A second `mmap(NULL, 4096, 3, 0x22, -1, 0)` |

All three tasks retire in each launch. From the fourth launch onward,
both pointers in `kernel.android_linker_test.mapping_reply` must equal
4294967296. Starting at launch five, look for a
`kernel.android_linker_test.tid_reply`. Check that the word in the
interpreter region stays 1 before registration, at commit and at
retirement. The observer exercises two rejected stages and two rejected
completions for each registration. From launch six onward, the observer
also rejects reuse of the registration token for the second `gettid`.

From launch seven onward, look for one `kernel.android_linker_test.access_reply`
per launch. Its `path_hex` field must equal `2f6465762f7572616e646f6d00`.
The first two reads leave the observer's destination unchanged. The
third delivers all 13 bytes, including the NUL. Replay checks the
pathname against the initialized read-only bytes of the retained image.

Each launch from the eighth includes one `kernel.android_linker_test.entropy_reply`.
Its provider is `rdrand`. Check for three rejected proposals, two rejected
completions, a verified readback and a 40-byte result. The observer
receives only metadata. The transcript omits the bytes and any digest of
them. The access result is still a fixture and the guest opens no device.

Each launch from the ninth records a
`kernel.android_linker_test.state_mapping_reply`. Check that `byte_length`
is 1104, `rounded_bytes` is 4096 and `thread_mapping_base` still names
the original allocation. The supervisor rejects a page-sized proposal,
a duplicate and a completion naming the earlier allocation.

The ninth launch holds the naming request. From the tenth onward, look for
`kernel.android_linker_test.vma_name_reply`. Check that the rejected
result is 1, the accepted result is 0 and `name_hex` includes the final
zero of `arc4random data`. Replay matches all 16 bytes against the
retained interpreter. The guest checks the live name and stack guard
at the next call. It records no guard value.

The tenth launch holds the scheduler query. From the eleventh onward, look for
`kernel.android_linker_test.scheduler_reply` with one rejected result
of 1 and a return value of 0. Both the earlier hold and this reply have
`argument_count=1` and `frame_projected=true`. Only the process ID is
an input. Unused arguments and saved general registers appear as zero.

The eleventh launch holds the third mapping request. From the twelfth onward,
check `kernel.android_linker_test.stack_mapping_reply` for six arguments,
a rejected 16 KiB proposal, two stage refusals and a rejected completion
with the earlier address `0x140000000`. The successful reply supplies
49,152 bytes at `0x180000000`. Both earlier allocations remain live.

The twelfth launch stops at sequence 13, syscall 10. Its `held` record
has three inputs, `[6442450944, 16384, 0]`. No permissions change there.

The thirteenth launch records `kernel.android_linker_test.stack_guard_reply`.
The observer first offers an invalid result of 1. The accepted reply returns
zero and leaves four pages inaccessible. Check `protected_pages=4`,
`writable_pages=8`, `guard_refused=true` and `suffix_verified=true`.
The guest keeps all twelve backing pages until it retires the mapping.

Launch thirteen holds sequence 14, syscall 131. The new descriptor is
at `0x7fff0000e930` and the old-stack destination is null. Look for
`argument_count=2` and `frame_projected=true`.

Launch fourteen adds `kernel.android_linker_test.altstack_reply`. The
observer reads the 24-byte descriptor once. A proposed result of 1 must
leave the same call pending. The zero reply registers the 32 KiB region
at `0x180004000` with flags zero. Check `descriptor_verified`,
`guard_preserved`, `registered` and `retired` in the receipt.

Launch fourteen holds sequence 15, syscall 157 with five projected
arguments. Replay checks the label at `0x600089c6` against the retained
linker, including its terminating NUL.

Launch fifteen adds `kernel.android_linker_test.stack_name_reply`.
The guest rejects result 1 and returns zero for the same pending call.
Check that `name_hex` encodes all 20 bytes of `thread signal stack`
including the NUL. The receipt covers only the registered 32 KiB suffix.
The guest checks both names, the registration and the four guard pages
again at sequence 16.

Launch fifteen holds syscall 10 with three projected arguments. It
requests read-only protection for ten interpreter pages. Launch sixteen
adds `kernel.android_linker_test.relro_reply`. The guest refuses result
1, then returns zero under the same caller ticket. Check that
`protected_pages` is 10 and that `contents_preserved`, `write_denied`,
`adjacent_writable` and `permissions_restored` are true. The guest checks
all 40,960 relocated bytes in private memory. The log contains no copy
of those bytes.

Launch sixteen holds sequence 17, syscall 157 with five projected
arguments. Bionic requests the name `.bss` for 114,688 bytes starting
at `0x6018d000`. Replay checks the label at `0x6000d478` against the
retained interpreter, including its NUL.

Launch seventeen adds `kernel.android_linker_test.bss_name_reply`.
Check that `name_hex` is `2e62737300` and `initialized_page_excluded`
is true. The first data page stays outside the label. The guest
compares all 29 data pages while the caller is suspended. After
the zero reply the caller can still write to these pages. The guest
rechecks the registered word, writable range, earlier names, signal
stack guard and read-only RELRO contents on the next call.

Launch seventeen holds sequence 18, syscall 10 and three projected
arguments. It requests read-only protection for 16,384 bytes starting
at `0x60198000`. This matches `__dl___libc_globals` in the pinned linker.
Expect 18 raw calls, 17 returns and 80 native operations in this launch.
The protection request stays pending in this launch.

Launch eighteen adds three `kernel.android_linker_test.globals_reply`
records. Check that each names the same four pages at `0x60198000`
and preserves RELRO. Sequences 18, 19 and 20 request protection
values 1, 3 and 1. The middle receipt alone has `write_denied=false`.
The guest checks all 29 data pages across each suspended exchange and
allows the caller to initialize its globals while they are writable.

Launch eighteen holds sequence 21, syscall 186 (`gettid`). Check
`argument_count=0` and `frame_projected=true`. All six argument words
are zero. Expect 21 requests, 20 returns and 89 native operations in
this launch. Teardown restores the original permissions.

Launch nineteen adds two `kernel.android_linker_test.thread_reply`
records. Sequences 21 and 22 use the same system call instruction and
different stack pointers. Each record must show a refused result of 2
followed by the registered value 1. Check that both requests and both
sets of projected frames have zero argument words. The second ticket
must follow the first, and the registered word must still read 1 at
retirement.

Launch nineteen's `held` record is sequence 23, syscall 9. Expect all six raw
inputs `[0, 4096, 3, 0x22, 0xffffffff, 0]` for a private, anonymous,
read-write page. The caller retires before this page is allocated.
Expect 23 requests, 22 returns and 95 native operations in this launch.

Launch twenty returns the new page at sequence 23. In
`kernel.android_linker_test.allocator_mapping_reply`, check for a refused
8,192-byte proposal, a refused duplicate and a refused result equal to
the stack base. Expect one new data frame, four page-table frames and
two leases. The three prior mappings remain live, including the guard.
Withdrawal must restore the original counts.

The twentieth launch’s `held` record is sequence 24, syscall 157. Verify that the
five inputs name precisely this page and that the sixth word is masked.
The retained interpreter must contain the 27 bytes of
`bionic_alloc_small_objects` including its NUL at `0x60009406`.
The guest stops before assigning the name. Expect 24 requests, 23
returns and 101 native operations in this launch.

Launch twenty-one resumes the caller from that same naming request.
In `kernel.android_linker_test.allocator_name_reply`, check for a
rejected result of 1 followed by a return of 0 on the same ticket.
The label belongs to the 4 KiB page returned at sequence 23. Check
`name_revalidated`, `name_retired` and the preservation of all three
earlier names, the signal stack guard, RELRO and the protected globals.

The last `held` record is sequence 25, syscall 9. It uses the same
six arguments and instruction as sequence 23 but has its own ticket.
The guest retires the caller before publishing a second page. Expect
25 requests, 24 returns and 104 native operations in this launch.

Regenerate older logs before verification. The verifier needs all
twenty-one launches and their matching retained files. Its input limit
is 576 KiB per boot and 4 KiB per record.

The dynamic program's `hello.c` output remains a result from the stock
emulator. See the [RELRO decision](https://github.com/exec-software/exec-anomalous/blob/ebb4880ff585d5f017ff159a60afbfd841d5136e/docs/adr/0277-protect-the-android-linker-relro-pages.md).
