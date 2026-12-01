# CLAUDE.md — vmsotel

Working notes for Claude Code. `README.md` says what is here and how to
run it; `docs/design.md` is the design. This file is about how to
change it without wasting a round trip to a machine you cannot reach.

vmsotel is an OpenTelemetry host-metrics agent for OpenVMS: it reads
the system services and posts OTLP/HTTP JSON to a collector on Linux.
The probes have been run on both machines (`docs/findings.md`).
Phase 1 -- the system metrics, sent over HTTP or TLS by an agent
running detached -- has run on both machines. The model and encoder,
the platform interface (POSIX), HTTP and TLS transport, the export
queue, the fake and VMS sources (`src/sources/`; the VMS one also built
here against `stub/` as `build/vmsotel_vmsstub`), the agent loop, and
`build_vms.com`, `vmsotel_start/run/stop.com` and `docs/operations.md`.
On VMS: the self-test matched SHOW and MONITOR, exports reached the
collector intact, the agent ran detached and stopped cleanly,
`descrip.mms` built both images (findings 42), and TLS exports went
through verified against the collector's certificate and were refused
without it (findings 43), and a clock set back 2 minutes did not
stall it (findings 44). A start from SYSTARTUP_VMS.COM has run on
AXPBOX (findings A21), and on an outside tester's three x86 nodes with
the released kit, along with a stop through SHUTDOWN.COM (findings,
"Field tests"; v0.1.1 there too, upgraded in place and removed).
`make check` also checks that the three build files agree.

Phase 2, per-process metrics for processes chosen by name or user
(`process.name`, `process.user`; WORLD), has run on both machines: the
collector's per-process CPU and memory equal SHOW SYSTEM exactly
(findings 32). It rested on findings 11, 12 and 31; nothing new needed
probing.

Phase 3, the operator log and the audit journal as OTLP logs
(`logs.opcom`, `logs.audit`; READALL), is built and has run detached
for an hour on both machines (findings 40): I64's operator-log records
and x86's audit records (live SSH login failures) reached the collector
with their own timestamps; on both it followed REPLY/LOG and SET
AUDIT/SERVER=NEW_LOG to the new versions without loss or repeats
(findings 41). Its probes (findings 33–38) are answered on both
machines; `docs/design.md`, "Phases", says what they decided. The
parsers are pure (`src/model/logparse.c`, tested on real records from
both machines); the reader is `src/sources/vms/vms_logs.c`, run here
against the stub's files, which the agent self-test writes to while
the agent reads them.

The PCSI kit (`kit/`, `src/launch/launch.c`; `docs/design.md`, "The
installation kit") has been built, installed and run on both machines,
and configured up, restarted at "boot" and removed on x86 (findings 45).
Installed, the agent runs as its own account, started by persona
(`VMSOTEL_LAUNCH.EXE`), as vms-beszel's agent is. `VMSOTEL_START`,
`_RUN` and `_STOP` serve both layouts. A file added to the kit touches
`kit/vmsotel.pcsi$desc` and `kit/make_kit.com` together;
`tools/check_kit.py`, in `make check`, fails if they drift.

## Where it lives

Its own repository, `issinoho/vmsotel`. It started under
`drafts/vmsotel/` in vmsguard (`issinoho/vmsguard`, public) and was
moved out with its history; the first three commits are from then.

It shares no code with vmsguard, but it was built by the same people on
the same two machines, so vmsguard's OpenVMS lessons apply. They are
copied below, because vmsguard's own `CLAUDE.md` does not load here.
Its **clean-room rule does not apply** — see Licensing. Where this file
or the design points at a vmsguard file for an example (its
`build_vms.com`, `src/proto/wg_crypto.c`), that file is reference only:
read it on GitHub if the session lacks it, and never assume code can be
shared.

## Build and test

```sh
make check     # the agent's unit tests; the encoder's golden
               # payloads against the OTLP schema; all probes against
               # stub/ and tools/fake_collector.py
make golden    # rewrite tests/golden/ from the encoder

build/vmsotel vmsotel.conf.example     # the agent, fake source
```

A golden payload changes only on purpose: run `make golden`, then read
the diff before committing it.

`PYTHON=<venv>/bin/python make check` with `opentelemetry-proto`
installed in that venv makes the fake collector parse every payload
against the official OTLP schema. On Python 3.14 that needs a recent
`opentelemetry-proto` (1.45.2 works); 1.27.0 pulls a protobuf that
fails to import there. Without it, only the JSON syntax is
checked, and it says so. Use the schema check for anything that changes
a payload.

The four system-service probes compile without `-pedantic`, because
pedantic C rejects `$` in identifiers and VMS names cannot avoid it.
Everything else keeps `-std=c99 -pedantic -Wall -Wextra -Werror`. Do
not weaken that further.

`make items` regenerates `probes/items_*.h` and the stub headers from
`probes/gen_items.py`. Edit the generator, not the output.

## The machines

Develop and test on Linux first. x86, I64 and the Alpha take SSH key
login as IAIN and can be driven from here with `tools/vms.sh x86|ia64|alpha`
(found 2026-11-12; until then the user ran everything on x86 and I64
and pasted the output back). Their `tools/nodes.conf` work directory is
a tree of this project's own, `USER$ROOT:[IAIN.VMSOTEL]` on x86 and
I64, apart from any clone of the user's. Ask before anything
system-wide (PRODUCT INSTALL, AUTHORIZE, SYSTARTUP) or anything that
reaches the operators (REQUEST).

| | x86-64 | Itanium rx2660 | VAX | Alpha |
| --- | --- | --- | --- | --- |
| OS | E9.2-4 (a QEMU guest) | V8.4-2L3 | V7.3 (SIMH VAXserver 3900) | V8.4-2L2 (Charon-AXP AlphaServer DS10L) |
| C | VSI C V7.7-003 | VSI C V7.4-001 | Compaq C V6.4-005 | VSI C V7.4-002 |
| TCP/IP | V6.0-30 | V6.0-31 | V5.1 | V6.0-31 |
| LAN interface | `IE0`, 192.168.0.80 | `WE1` | `XQA0`, 192.168.0.98 | 192.168.0.100 |

The VAX (probes, and `VMSOTEL.EXE` built by `build_vms` and by
`MMS/MACRO=VAX=1`, self-tested, and run detached for an hour with
processes and logs, and run unprivileged; the kit installed and the
agent started as its own account; `docs/findings.md`, "VAX") can be driven
from here, with the user's say-so, by
`~/projects/vms-site-config/tools/vax.py` (Telnet and FTP; it has no
SSH): `vax.py put LOCAL 'SYS$SYSDEVICE:[WORK.VMSOTEL]name'`, then
`vax.py dcl '@SYS$SYSDEVICE:[WORK.VMSOTEL]build_probes RUN'`. Set
`TMPDIR` to the scratchpad. A run is cut off after `VAX_TIMEOUT`
seconds (600), shorter than `build_probes LOGS`; give it 1700. Other
projects (vms-hass) use the same VAX at the same time: keep to
`[WORK.VMSOTEL]` and leave their `VAXRUN_*` files alone.

The Alpha, AXPBOX (`docs/findings.md`, "Alpha"), has SSH key login as
IAIN and is driven from here by `tools/vms.sh alpha ...` (the vms-*
family's script; copy `tools/nodes.conf.example` to the git-ignored
`tools/nodes.conf`). The tree lives in `DISK$WORK:[IAIN.VMSOTEL]`; push
files with `vms.sh alpha put FILE -- SUBDIR`. Interactive SSH sessions
there end early or never start the procedure, so run anything longer
than a minute with `vms.sh alpha batch LOCAL.COM` (SUBMIT, then the
batch log is fetched). IAIN has **every privilege by default** there:
an unprivileged test must turn them off first. It has SSL3 3.0 and
MMS V4.0-5; `descrip.mms` builds there. The hass agent runs
on it too.

The test collector runs in Docker on **docker-nuc, 192.168.0.218**
(not the development laptop). The probes default to it: port 4318 for
plain HTTP, 4319 for TLS. It has its own clone of this repository at
`~/projects/vmsotel`; commands for it must `cd` there first.

Do not assume a finding on one machine holds on another. The point
of having several is that they differ in architecture, OS version and
compiler. The Alpha found, the first time it ran, that `RMI$_FRLIST`
and `MODLIST` take only a longword there, though x86 and I64 take a
quadword.

## Hard constraints

- **The agent and the probes build on VAX**, whose compiler is C89 with
  no `long long`, `__int64` or `snprintf`, and predefines `vms`, `vax`,
  `VMS` and `VAX`. So: touch `vo_u64` only through the `vo_q*`
  operations in `vo_types.h` (the probes have `probe_q`), use
  `vo_snprintf`, and print a `vo_u64` with `vo_qstr`. `make check`
  enforces it: `make check-soft` builds the agent as VAX does and runs
  every test on it, and compiles the VAX sources and the probes as
  C89. `docs/design.md`, "VAX", has the rest.
- **C99, not C11.** VSI C is GEM-based. No `_Generic`,
  `_Static_assert`, anonymous structs or unions, VLAs, C11 atomics or
  `<threads.h>`.
- **No C++.** That is why this is not a port of opentelemetry-cpp.
- **Item lists assume 32-bit pointers.** `probe_ile3` is
  item_list_3 only when `sizeof(void *) == 4`. The system-service code
  builds without `/POINTER_SIZE`. Code linking the OpenSSL `..._SHR32`
  images uses `/POINTER_SIZE=32`. Mixing the two crashes inside OpenSSL
  at a sign-extended address.
- **Encoder and model do no I/O** and have no VMS dependency, so they
  are tested on Linux. VMS-specific code lives in the sources only.
- **The platform interface stays platform-neutral**: no `sockaddr`, no
  file descriptors, no `timeval` in the header, so a `$QIO`
  implementation remains possible.
- **Wire formats are written explicitly.** No packed structs, and
  byte order is always stated.

## Lessons inherited from vmsguard — each cost a round trip

- **Probe before building.** A facility being declared in a header
  proves nothing on VMS. Each *(probe)* in `docs/design.md` must be
  answered on both machines before code depends on it.
- **Give complete commands, never placeholders.** `<collector ip>` in
  a pasted command wastes a round trip. Look the value up.
- **Undefined symbols are link *warnings* on VMS.** The image builds
  and crashes when it reaches the missing routine. Every LINK in a
  `.com` file checks `$SEVERITY` and deletes the image on a warning.
  `ON ERROR` does not catch warnings.
- **A new source file or dependency touches three build files**:
  `Makefile`, the DCL procedure, and (once it exists) `descrip.mms`.
  Only the first runs here, and the other two fail quietly on a
  machine you cannot see. Open all three in the same edit.
- **The OpenSSL header version is chosen by the logical name
  `OPENSSL`,** not by `/INCLUDE_DIRECTORY`. The kits ship headers flat
  in `[INCLUDE]`. Define it `/JOB` to match the image being linked, and
  deassign it on every exit path. `build_probes.com` shows how.
- **Case on the DCL command line.** Unquoted arguments to a C foreign
  command arrive lowercased; git has been seen preserving case.
  Quote anything case-sensitive. Type git subcommands in lowercase.
- **`$GETRMI` writes its return length as a longword**, not the word
  item_list_3 declares (x86, found in this project after two crashed
  runs). A 2-byte return length on the stack loses its neighbour.
- **`gettimeofday` is absent.** Use `time()` for UTC seconds, once
  `probe_syi` has shown it is UTC, or `$GETTIM` for intervals.
- **Commands for the user to paste must not depend on the default
  directory.** `build_probes.com` sets default to its own directory and
  restores it on exit.

Unproven on VMS so far, and checked by the probes: `printf("%llu")`
(nothing in vmsguard has printed a `long long` there), and `atoll`
(avoided, `strtol` is used).

## Testing

- **Watch both ends.** A 200 from the collector proves only that the
  JSON parsed. The collector's debug output, and MONITOR or SHOW on VMS,
  are the other end.
- **A test that cannot fail is not a test.** Confirm a new check fails
  without the fix. The CPU-unit check in `probe_rmi` was confirmed
  that way, against a stub reporting one CPU's ticks.
- **The stub only tests logic.** `stub/vmsstub.c` invents its values
  and item codes. Its job is to exercise the probes' branches — refused
  items, longword-only buffers, NOPRIV and SUSPENDED processes,
  unmounted disks — not to say what VMS returns.

## Licensing

OpenTelemetry's specification and `.proto` files are Apache-2.0, so
they can be read and followed directly. vmsguard's clean-room rule
exists because of WireGuard's GPLv2 kernel module and does not apply
here.

vmsotel itself is **MIT** (`LICENSE`), as vmsguard is. Following the
OTLP specification and `.proto` files to write our own code is fine.
Copying Apache-2.0 code verbatim is not, unless its licence notice
travels with it — so write the code, don't paste it.

## Recording what the probes show

Probe results go in `docs/findings.md`, one row per question per
machine, with the pasted evidence quoted. Update `docs/design.md`
wherever a finding changes it, and remove the *(probe)* marker. Never
mark a question answered from one machine's output.

## Commits

**Stage files by name; never `git add -A` or `git commit -a` over
untracked files.** On 2026-11-01 `git add -A` swept a password file
someone had put in `tools/` into a commit pushed to this public
repository; history had to be rewritten and the password changed.
Check `git status --short` before every commit, and add anything
local that must never go out to `.gitignore`.

Explain why, not just what — especially the reasoning behind a VMS
workaround, since that is what makes it defensible later. Record what
was verified and how, and say plainly what has not run on VMS.
