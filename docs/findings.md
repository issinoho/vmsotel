# Probe findings

One row per question per machine. Quote the line of output that settles
it. A question is answered only when both machines have a row.

Machines: **x86** = E9.2-4 on QEMU ("QEMU Standard PC (Q35 + ICH9,
2009)"), 2 CPUs, VSI C `__DECC_VER 70790003`. **I64** = rx2660,
V8.4-2L3, "HP rx2660 (1.59GHz/6.0MB)", 1 CPU, VSI C `__DECC_VER 70490001`.

Runs so far, all **x86, 2026-10-31**, user IAIN:
1. 20:17, probes from 2be172f, nearly every privilege enabled.
2. 21:28, probes from 7f5ebdb, same privileges (`Process privileges:`
   ACNT … WORLD).
3. 21:28, probes from 7f5ebdb, in a subprocess with
   `Process privileges: NETMBX TMPMBX` only.
4. ~21:34, `probe_rmi` alone from 2eacec7, privileged (4a) and in a
   NETMBX/TMPMBX subprocess (4b).
5. ~21:38, `probe_rmi` alone from 448033c (longword return length),
   privileged; then `MONITOR STATES/SUMMARY` for 5 s.

Runs on **I64 (MYI64), 2026-10-31 21:40**, user IAIN, probes from
890bde9: run 1, full, with the same privileges as x86 (ACNT … WORLD);
the unprivileged run in a NETMBX/TMPMBX subprocess did not start (see
Surprises). Run 2, 21:47, after `SET SECURITY/OWNER=[IAIN]` on the
clone: full, NETMBX/TMPMBX only, log in `SYS$LOGIN`.

Collector output on docker-nuc not yet pasted for either machine.

| # | Question | x86 | I64 | Evidence / notes |
| --- | --- | --- | --- | --- |
| 1 | All six probes build; no LINK warnings | yes | yes | x86: `built:  probe_syi probe_rmi probe_jpi probe_dvi probe_otlp probe_otlp_tls`, no FAILED line. I64: `built:  probe_syi probe_rmi probe_jpi probe_dvi probe_otlp probe_otlp_tls`, no FAILED line |
| 2 | `printf("%llu")` works | yes | yes | x86: `printf %llu check: 12345678901`. I64: `printf %llu check: 12345678901` |
| 3 | Item-list layout is 12 bytes | yes | yes | x86: `item list entry: 12 bytes, pointers 4 bytes`. I64: `item list entry: 12 bytes, pointers 4 bytes` |
| 4 | `SYI$_` items: which are declared, which accepted | all but one | all but one | x86: every item accepted except `SYI$_FREE_PAGES  not declared in <syidef.h>`. Not needed: free memory comes from `RMI$_FRLIST`. `HW_MODEL` 2 bytes, `CLUSTER_MEMBER` 1, `CLUSTER_NODES` 2, `MAXPROCESSCNT` 2 — not all longwords. I64: the same — `SYI$_FREE_PAGES  not declared`, the rest accepted with the same sizes as x86 |
| 5 | `time()` is UTC | narrowed | not settled | x86: `time()` = `$GETTIM` = `$GETTIM minus differential` = `2026-10-31T20:17:43Z`, but the differential is 0 (GMT), so local time and UTC are the same and this cannot tell them apart. Needs a run while a nonzero differential is in force. I64: also `SYS$TIMEZONE_DIFFERENTIAL 0`, all three readings `2026-10-31T21:40:34Z`; cannot tell x86, subprocess with `DEFINE SYS$TIMEZONE_DIFFERENTIAL "3600"`: `time()` stayed at `$GETTIM` (`1793483746` both) and ignored the process-level value — `time() differs from local-minus-differential by 3600 s`. So the C RTL takes the system's differential, not a process logical; whether it subtracts it is still unseen while the system value is 0 |
| 6 | `SYS$TIMEZONE_DIFFERENTIAL` defined and correct | defined | defined | x86: `SYS$TIMEZONE_DIFFERENTIAL  0`, `SYS$TIMEZONE_NAME  GMT`. Correct for UK winter; see Surprises on boot time. I64: `0`, `GMT`, same rule `GMT0BST^1,M3.5.0/01,M10.4.0/02` |
| 7 | `RMI$_` items: declared, accepted, byte size | all 38 | all 38 | x86 run 4: every item declared and accepted. **Quadword** (accepts len 8, `retlen 8`): the eight `CPU*` modes, `FRLIST`, `MODLIST`. **Longword only** (len 8 → `queue 00000014` = SS$_BADPARAM, len 4 → `retlen 4`): everything else, including `PROCS`. Runs 1–3 crashed: see Surprises, return length. Run 5, with a longword return length: no `GUARD changed` line for any item. I64: identical item set and sizes (quadword `CPU*`, `FRLIST`, `MODLIST`; longword-only the rest). No `GUARD changed` line — but this probe already gave a longword return length, so I64 writing 2 or 4 bytes cannot be told apart |
| 8 | CPU mode counters are 10 ms ticks summed over CPUs | yes | 10 ms ticks | x86 run 4a: `sum of deltas 1012 over 5.18 s` = `97.7 units per second per active CPU`, 2 CPUs; 4b `97.3`. That sum includes `CPUINTSTK`'s negative delta (−14, −20); without it 99.0 and 99.2. Run 5, which leaves it out: `7 mode items accepted, sum of deltas 1006 over 5.08 s` = `99.0`. `CPUINTSTK` is not usable: see Surprises. I64: `8 mode items accepted, sum of deltas 504 over 5.05 s` = `99.8`, `CPUINTSTK` normal (`695781`, +0). One CPU (`ACTIVECPU_CNT 1`), so summing over CPUs is shown by x86 only |
| 9 | `$GETRMI` works unprivileged | **yes** | **yes** | x86 run 4b (NETMBX, TMPMBX): every item `ok`, same sizes and plausible values as 4a. I64: the unprivileged run did not start — `%DCL-E-OPENIN … build_probes.COM … -RMS-E-PRV`; see Surprises. I64 run 2 (NETMBX, TMPMBX, after the ownership fix): every item `ok`, `sum of deltas 502 over 5.03 s` = `99.9`. **Answered on both** |
| 10 | Which `RMI$_` items are counters and which gauges | see notes | same as x86 | x86 run 4, by size and 5 s delta. **Counters**: `CPU*` (except `CPUINTSTK`), `FAULTS`, `PREADS`, `PWRITES`, `PREADIO`, `PWRITIO`, `GVALFLTS`, `DZROFLTS`, `TRANSFLTS`, `DIRIO`, `BUFIO` (`645065712 → 645068377`), `MBREADS`, `MBWRITES`; `SYSFAULTS`, `ISWPCNT` were 0. **Gauges**: `PROCS` (39/40), `FRLIST` (`+12`), `MODLIST`, and the state counts `COM` … `CEF` (`LEF 14 → 13`). `BUFIO` at 6.45 × 10⁸ after 8.2 days (≈ 78 M a day) wraps its longword about 7 weeks from now. I64: same split; `BUFIO 1904861111`, `DIRIO 80220279` counters, `FRLIST +1`, `LEF 16 → 15` gauges |
| 11 | `JPI$_PPGCNT`/`GPGCNT` are pages or pagelets | **pagelets** | **pagelets** | x86: `MARIADBD_3306 … 209664` vs SHOW SYSTEM Pages `13104`; `LTPHP_19000 62464` vs `3904`. Ratio exactly 16 = 8192 / 512. SHOW SYSTEM's column is pages. I64: `LTPHP_19000 38688` vs SHOW SYSTEM `2418`; ratio 16. **Answered on both** |
| 12 | Processes visible unprivileged vs `SHOW SYSTEM` | **own only** | **own only** | x86 run 3: `processes returned  3`, `NOPRIV  38` — IAIN's three processes; 3 + 38 = 41 = SHOW SYSTEM's 41 lines. Privileged run 2: `40`, `NOPRIV 0` = SHOW SYSTEM's 40. The scan does not stop at NOPRIV, it skips. I64: privileged only, `processes returned 42`, `NOPRIV 0` = SHOW SYSTEM's 42; unprivileged run did not start. I64 run 2: `processes returned 3`, `NOPRIV 40`; 3 + 40 = 43 = SHOW SYSTEM's 43 lines. **Answered on both** |
| 13 | Full `$GETJPI` scan cost | 1–2 ms | 1 ms | x86: `scan took 2.0 ms` (42 processes), `1.0 ms` (40), `1.0 ms` unprivileged. I64: `scan took 1.0 ms` for 42 processes, privileged. I64 run 2: `0.0 ms` unprivileged (3 returned) |
| 14 | `$DEVICE_SCAN` finds every disk in `SHOW DEVICE D` | yes, and more | yes | x86: `7 disks found` — all five of SHOW DEVICE D (DMM0, DKA0, DKA100, DKA200, DKA300) plus `LDM0` and `LDM2585`; see Surprises. I64: `2 disks found` = SHOW DEVICE D's `DKA800`, `DNA0`. **Answered on both** (x86 adds LD devices) |
| 15 | `DVI$_FREEBLOCKS` matches `SHOW DEVICE D` | yes | yes | x86 run 2, exact on all three mounted D disks: `20008384`, `1132080`/`1132064` (DKA200, busy), `7313558`; run 3 `1131408` = `1131408`. Unprivileged too. I64: `48116480` = `48116480`. **Answered on both** |
| 16 | Shadow-set items available | accepted; untested | accepted; untested | x86: `SHDW_MASTER`, `SHDW_MEMBER` accepted, 1 byte, all 0; `SHDW_MASTER_NAME` 0 bytes. No shadow sets on this system, so behaviour on a member is unseen. I64: same items accepted, no shadow sets either. Still unseen on a shadowed disk |
| 17 | `DVI$_OPCNT` is cumulative | yes | yes | x86: `DKA0: 6460564 -> 6460716 (+152)`, `DKA300: 158705019 -> 158705083 (+64)` over 5 s. Longword. I64: `DKA800: 1868831249 -> 1868831262 (+13)`. Longword, already at 1.87 × 10⁹ after 14 days — wraps in about 2½ weeks. **Answered on both** |
| 18 | TCP and HTTP exchange to the collector; HTTP 200 | yes | yes | x86: `ok TCP connect`, `HTTP/1.1 200 OK`, body `{"partialSuccess":{}}`. I64: `HTTP/1.1 200 OK`, `{"partialSuccess":{}}`. **Answered on both** |
| 19 | Collector shows the data points | yes | yes | docker-nuc, otelcol 0.111.0 debug exporter: every export from both machines decoded — x86 at 20:17:56 and 20:17:57 (http, https), 21:28:28 ×2, 21:28:42–43 ×2; I64 at 21:40:58 ×2 and 21:47:22 ×2. Each: `resource metrics: 1, metrics: 2, data points: 2`, resource `host.name: Str(x86vms.issinoho.com)` / `Str(myi64.issinoho.com)`, `os.type: Str(openvms)`; `vmsotel.probe.heartbeat` as `Gauge`, `vmsotel.probe.exports` as `Sum`, `IsMonotonic: true`, `AggregationTemporality: Cumulative`, attribute `vmsotel.transport: Str(http)` / `Str(https)`. **Answered on both** |
| 20 | libssl image name and family found | SSL3 | SSL3 | x86: `OpenSSL: SYS$LIBRARY:SSL3$LIBSSL_SHR32, SYS$LIBRARY:SSL3$LIBCRYPTO_SHR32, headers SSL3$INCLUDE`; `OpenSSL 3.0.21 9 Jun 2026`. I64: `SYS$LIBRARY:SSL3$LIBSSL_SHR32 …`, `OpenSSL 3.0.22 25 Aug 2026`. **Answered on both** |
| 21 | TLS handshake; version and cipher | yes | yes | x86: `negotiated TLSv1.3, TLS_AES_128_GCM_SHA256`, then HTTP 200. I64: `TLSv1.3, TLS_AES_128_GCM_SHA256`, HTTP 200. **Answered on both** |
| 22 | Certificate verifies with `--cafile` | not run | not run | optional, not run; `build_vms RUN` with `collector.crt` present answers it. x86 2c run: `TLS run skipped: needs collector.crt here`. I64: also skipped |
| 23 | `SYI$_MEMSIZE`, `RMI$_FRLIST`, `RMI$_MODLIST`: pages or pagelets | **pages** | **pages** | `build_vms SELFTEST`: the self-test's raw values beside `SHOW MEMORY/PHYSICAL`. Until answered, the agent sends no memory metrics. x86 2c self-test against SHOW MEMORY/PHYSICAL (pages), 5 s apart: `SYI$_MEMSIZE 930264` = `Total 930264` (`Main Memory (7.09GB)` = 930264 × 8192); `RMI$_FRLIST 696387` vs `Free 696389`; `RMI$_MODLIST 24836` vs `Modified 24830`; MONITOR PAGE `Free List Size 696361`, `Modified List Size 24828`. I64: `SYI$_MEMSIZE 524240` = `Total 524240` (`Main Memory (3.99GB)`); `RMI$_FRLIST 349796` vs `Free 349743`; `RMI$_MODLIST 1859` vs `Modified 1857`; MONITOR PAGE `Free List Size 349748`, `Modified List Size 1853`. **Answered on both**: reported from then on |
| 24 | `SYI$_PAGEFILE_PAGE`, `_FREE`: pages or pagelets | **pages** | **pages** | the same run, beside `SHOW MEMORY/FILES`. Until answered, no `system.paging.usage`. x86: `SYI$_PAGEFILE_PAGE 233216` = SHOW MEMORY/FILES `Total size of all paging files: 233216` (`8KB pages`); `SYI$_PAGEFILE_FREE 233216` = `Free` 172688 + 60528. Note `Total committed paging file usage: 61612`: FREE is space not yet written, not uncommitted space. I64: `524744` = `PAGEFILE.SYS` `Free 524744`, `Size 524744` (`8KB pages`). **Answered on both** |
| 25 | The agent builds, links clean, and its self-test matches SHOW and MONITOR | yes | yes | `build_vms SELFTEST`. x86: `built: vmsotel.exe vmsotel_tls.exe`, no warnings; self-test `self-test read everything`. CPU `99.7` ticks per CPU-second, idle 99.6% vs MONITOR MODES `Idle Time 197.72` of 200; buffered I/O `5.8`/s vs MONITOR IO `5.83`; disks `19981008`, `1127520`, `7331072` = SHOW DEVICE D exactly, memory disk LDM2585 skipped; interrupt `WENT BACKWARDS (-28)`; uptime `8 06:16:08` vs SHOW SYSTEM `8 07:14:58`, the expected hour (agent started after the summer-time change). I64: `built: vmsotel.exe vmsotel_tls.exe`, no warnings; CPU `100.0` ticks per CPU-second, kernel 0.2% vs MONITOR `0.16`; buffered I/O `10.4`/s vs `10.33`; states `cur 1 lef 15 hib 26` = MONITOR STATES exactly; disk `48108624` = SHOW DEVICE D; uptime `13 23:46:58` vs `14 00:47:24`, the expected hour. **Answered on both** |
| 26 | The agent's exports reach the collector from VMS | yes | yes | `build_vms RUN`, with the collector's output on docker-nuc. x86 `RUN`: `done: 3 collections, 3 sent, 0 failed attempts, 0 dropped`, and `CLOCK: this system is 8 s behind the collector`. Collector side not yet pasted. I64 `RUN`: `done: 3 collections, 3 sent, 0 failed attempts, 0 dropped`, and no CLOCK warning: within 2 s now, where the probes measured 13–14 s behind (NTP, `TCPIP$NTP_1`, may have caught up). Second `RUN` with memory reported, from b149bc9: x86 23:09:30–50 (`3 sent`, `CLOCK: … 7 s behind`), I64 23:10:41–23:11:02 (`3 sent`, no warning). Collector side, I64's third export (debug exporter, docker-nuc): `system.paging.usage` free `4298702848` = 524744 × 8192; `system.process.count` cur `1`, lef `15`, hib `26`; `system.filesystem.usage` `11790336000` + `24629739520` = 71132960 × 512; `system.disk.operations` `1868889233`, start `23:10:41` (agent start); boot-based start `2026-10-17 23:18:20`; `vmsotel.exports` sent `2`; `vmsotel.clock.skew` `0`. Defect: `vmsotel.collection.duration` `0.000000`, since the VMS UTC clock is time(), whole seconds -- to be timed with $GETTIM in 2d |
| 27 | Detached start, stop file, logged shutdown (2d) | yes | yes | Both, from 84540ea, started by IAIN with `@[.vmsotel]vmsotel_start`: `%RUN-S-PROC_ID`; VMSOTEL_RUN.LOG `Process privileges: NETMBX TMPMBX` only; clock check passed (the agent started). `vmsotel_stop`: `acknowledged; waiting for it to finish sending`, `stopped`; VMSOTEL.LOG ends `stopped: 3 collections, 3 sent, 0 failed attempts, 0 dropped`, exit `%X00000001`. Not yet seen: a start from SYSTARTUP_VMS.COM, a stop with exports queued, TYPE of the log while running |
| 28 | `vmsotel.collection.duration` from $GETTIM | | yes | I64 collector: `Value: 0.009000`, where it was `0.000000` from time(). x86 not pasted |
| 29 | Collector values against MONITOR SYSTEM | | yes | I64, 23:25–23:27: process count `cur 1` + `lef 16` + `hib 26` = 43 = MONITOR `Process Count 43.00`; page file free `4298702848` = 524744 × 8192; filesystem used + free = 71132960 × 512; `vmsotel.clock.skew -1`. Rates need two exports' counters; only the last export was pasted |
| 30 | Phase 1 review fixes (20a48fd): negative CPU counter dropped at once; TYPE of the live log | yes | | x86, 2026-11-01 01:16:22: `cpu mode interrupt is unusable (it went backwards, or reads as negative); not reported` in the same second as `starting`, where 84540ea logged it a minute later after one export carried it. TYPE of VMSOTEL.LOG during the run worked, no RMS-E-FLK. Stop clean: `stopped: 3 collections, 3 sent, 0 failed attempts, 0 dropped`. The clock-step guard is not observable in a normal run; Linux test only |
| 31 | `JPI$_CPUTIM` is 10 ms ticks (for phase 2) | **yes** | **yes** | From the probe_jpi runs already recorded: x86 `MARIADBD_3306 … 290331` against SHOW SYSTEM `00:48:23.31` (2903.31 s), `LTPHP_19000 … 7805290` against `21:40:52.90`; I64 `BESZEL_AGENT … 131236` against `00:21:52.36`, `LTPHP_19000 … 11` against `00:00:00.11`. Exact on all four. A longword: about 497 days of one process's CPU before it wraps |
| 32 | Phase 2 per-process metrics on VMS | **yes** | **yes** | x86, a64b1b5, 2026-11-01 01:29: the self-test saw `40 visible, 0 refused` = SHOW SYSTEM's 40 lines, and the 12 it printed equal SHOW SYSTEM exactly on CPU and Pages (`SWAPPER 22.18 … 17`, `QUEUE_MANAGER 340.22 … 317`, `ACME_SERVER 76.39 … 425`). VMSOTEL_START with `process.user = LIGHTTPD`, `process.name = BESZEL*`: `privileges NOSAME,NETMBX,TMPMBX,WORLD`; the log has `per-process metrics for 1 name and 1 user patterns` and no could-not-be-read line, so WORLD reached the detached process; `3 sent`. Collector, x86 first export (01:29:26) against SHOW SYSTEM of the same second, exact for all six chosen: `LTPHP_19000 … 80607.040000` = `22:23:27.04`, `29851648` = 3644 × 8192 = Pages `3644`; `LTPHP_19001 14674.44` = `04:04:34.44`, 3837 pages; `LTPHP_19002 4765.36`, 3412; `LTPHP_19003 3243.19`, 3483; `VMSLIGHTTPD 2308.45`, 2549; `BESZEL_AGENT 1472.83` = `00:24:32.83`, `10739712` = 1311. MARIADBD and the rest absent, as chosen. I64 (VMS side not pasted): the same six, memory equal to its earlier SHOW SYSTEM Pages (`LTPHP_19000 19808256` = 2418, `VMSLIGHTTPD` 1284, `BESZEL_AGENT` 1399), CPU consistent (`LTPHP_19000 0.11`). Busy processes' CPU rises export to export (80607.04, 80610.77, 80622.91), idle ones stay flat. **Answered on both** |
| 33 | Phase 3: the operator log opens for shared reading while OPCOM writes it; with what privilege | privileged only | privileged only | `build_probes LOGS`, privileged and in a NETMBX/TMPMBX subprocess: probe_logs `open the operator log`, and DIRECTORY/OWNER/PROTECTION of it. x86, 945bbbd: privileged `ok open the operator log for shared reading`; with NETMBX/TMPMBX only `open: %RMS-E-FNF` -- `OPERATOR.LOG;249 … [SYSTEM] (RWED,RWED,RE,)`, and DIRECTORY of SYS$MANAGER itself refused (`insufficient privilege`), so the file is not even found. The agent would need READALL or SYSPRV. No `OPC$*` logicals: the default SYS$MANAGER:OPERATOR.LOG I64 (2026-11-01 09:57, probes from 945bbbd, as `git pull` refused the rewritten history): privileged `ok open the operator log for shared reading`; NETMBX/TMPMBX `open: %RMS-E-FNF` and DIRECTORY `OPERATOR.LOG;21 insufficient privilege or object protection violation`; `[SYSTEM] (RWED,RWED,RE,)`; no `OPC$*` logicals. **Answered on both**: READALL or SYSPRV |
| 34 | Its record format and what a message looks like | VAR | VAR | probe_logs: record format line and the last records. x86: `record format VAR (2), longest record 0, attributes 02` (carriage return); 817 records; messages are a `%%%%%%%%%%%  OPCOM  31-OCT-2026 23:53:37.18  %%%%%%%%%%%` line, the text lines, and an empty record between messages; hourly `Logfile time stamp` I64: `record format VAR (2), longest record 0, attributes 02`, the same message layout (`%%%%%%%%%%%  OPCOM   1-NOV-2026 09:56:23.82  %%%%%%%%%%%`, `Message from user DECNET on MYI64`, text lines, empty record). But `4506208 records`, `OPERATOR.LOG;21 312425` blocks, one version since 17 October: the agent cannot read it from the start each interval (see 38). **Answered on both** |
| 35 | A new message appears on a stream already open (tail), or only after reopening | **reopen; minutes late** | **reopen; minutes late** | probe_logs `--request`: `tailing works` or `tail by reopening`. x86 run 1 (945bbbd): marker seen neither after 5 s nor after reopening. x86 run 2 (b822d38, 09:53): `system() returned 1`; `on the open stream after 5 s: 0 new records` … `after 60 s: 0 new records`; `after reopening: 7 new records`, among them `%%%%%%%%%%%  OPCOM   1-NOV-2026 09:53:17.66` / `Message from user IAIN on X86VMS` / `_X86VMS$FTA5864:, vmsotel probe_logs marker 1793526797`; `ok the marker appeared after reopening: tail by reopening`. OPCOM wrote it within a second of the REQUEST, yet a stream opened before it never saw it in 60 s, so the agent must reopen the log each interval and skip what it has read (and start again when a new version appears). Run 1's miss is unexplained; it reopened after only 5 s. REPLY/STATUS from the probe's terminal gave `An illegal operator request was made` (the terminal is not enabled as an operator), so which classes the log takes is still unseen; REQUEST's class reaches it I64: the old probe (5 s, then reopen) saw the marker neither way, as x86's run 1 did, three runs out of three; round 2 not yet run there x86 run 3 (5d24bd2, 10:14): `on the open stream after 60 s: 0 new records`, then `after reopening: 0 new records`, `FAIL the marker never appeared` -- so run 2's reopen is not the whole story. In run 2 the marker (`09:53:17.66`) arrived together with a `Logfile time stamp` OPCOM wrote at `09:53:37.32`; it looks as if OPCOM writes when it chooses, and a reopen only sees what it has written. Next run (probes after 5d24bd2) polls the open stream and a fresh reopen together every 15 s for up to 10 minutes and reports when each first shows the marker I64, two runs of 5d24bd2 (10:14, 10:18): `on the open stream after 60 s: 0 new records`, `after reopening: 0 new records`, `FAIL the marker never appeared`. No OPCOM message at all fell inside either minute: I64's last records each time were the five-minutely DECnet event (`10:11:23.82`, `10:16:23.82`), the next due after the wait ended. Next run (after aef0e61): the 10-minute wait, and a count of earlier runs' markers found in the log on the first read, which says whether REQUEST ever reaches the log there x86 run 4 (0ea46a3, 10:25): `markers from earlier runs of this probe: 3`, the last `%%%%%%%%%%%  OPCOM   1-NOV-2026 10:14:18.63` / `_X86VMS$FTA5864:, vmsotel probe_logs marker 1793528058` -- run 3's, stamped within a second of being sent, absent from run 3's reopens for 60 s, present by 10:25; only its four records (blank, header, sender, text) had been added. Run 4's own marker: `after 600 s: open stream 0 new, reopened 0 new`. So across four runs: the open stream never once showed a new record, even when a reopen did (run 2); a reopen showed the marker after about 60 s (run 2), after 1 to 11 minutes (run 3), and not within 10 minutes (run 4). When a message reaches the file is OPCOM's choice; the time it happened is in its header line. **Design, x86**: reopen each interval, resume by RFA (38), take each message's time from its OPCOM header and the read time as observed time, and accept minutes of latency. The next run's earlier-marker count will show when run 4's arrived I64 run (0ea46a3, 10:25): `markers from earlier runs of this probe: 7`, the last `OPCOM   1-NOV-2026 10:19:38.43` / `_MYI64$FTA841:, vmsotel probe_logs marker 1793528378` -- the 10:18 run's, stamped at once, absent from that run's reopens until 10:20:38, present by 10:26:24. This run: `after 600 s: open stream 0 new, reopened 0 new` -- not even the five-minutely DECnet events OPCOM certainly logged at 10:31:23 and 10:36:23. So OPCOM holds what it logs and writes it to the file in batches, minutes apart; every time seen on both machines fits a batch about every 15 minutes (x86 ~09:54, between 10:15 and 10:25, none 10:25–10:35; I64 between 10:20:38 and 10:26:24, none 10:26–10:36), but that period is inferred, not measured. **Answered on both**: a stream left open never sees new records; a reopen does, once OPCOM has written them. The agent reopens each interval, resumes by RFA (38), dates each message by its OPCOM header line, and reports the read time as observed time; operator messages arrive up to about a quarter of an hour late. Lower latency would need an operator mailbox (OPER), held back in design.md |
| 36 | The audit journal opens for shared reading; with what privilege | privileged only | privileged only | probe_logs `open the audit journal`; SHOW AUDIT/JOURNAL. x86: privileged `ok open the audit journal for shared reading`; unprivileged `open: %RMS-E-PRV` -- `SECURITY.AUDIT$JOURNAL;4 … [SYSTEM] (RWED,RWED,RE,)`. SHOW AUDIT/JOURNAL: `Destination: SYS$COMMON:[SYSMGR]SECURITY.AUDIT$JOURNAL`, `Monitoring: enabled`; unprivileged `%SYSTEM-F-NOSECURITY` I64: privileged `ok open the audit journal for shared reading`; unprivileged `open: %RMS-E-PRV`; `SECURITY.AUDIT$JOURNAL;3 … [SYSTEM] (RWED,RWED,RE,)`; SHOW AUDIT/JOURNAL the same destination, unprivileged `%SYSTEM-F-NOSECURITY`. **Answered on both** |
| 37 | Audit record format, sizes, and layout against NSADEF | **NSAMSGDEF fits** | **NSAMSGDEF fits** | probe_logs hex dumps and its NSAMSGDEF decoder, beside the NSADEF lines LOGS prints. x86 run 1: `record format VAR (2), longest record 32767`; 127 records of 121 to 196 bytes. NSADEF is in SYS$STARLET_C.TLB, not SYS$LIB_C.TLB (`%LIBRAR-E-LOOKUPERR … SYS$LIB_C.TLB`): `NSA$C_MSG_HDR_LENGTH 20`, NSAMSGDEF = word type, word subtype, word flags, word packet count, word record size, byte spare, byte version, 3 spare words, word facility; packets are word size (including the 4-byte header, `NSA$C_PKT_HDR_LENGTH 4`), word type, data. x86 run 2 (b822d38): `decoded by NSAMSGDEF: 756 records consistent, 0 not`, `ok every record's packets add up to its NSA$W_RECORD_SIZE`. Packet codes from NSADEF match their contents: 6 `AUDIT_NAME` `SECURITY`, 3 `ALARM_NAME` `SECURITY`, 41 `PROCESS_ID` `1f ef 00 00`, 42 `PROCESS_NAME` `SSH$SSH_5627`, 56 `USERNAME` `SSH$SSH` or `<login>`, 48 `FINAL_STATUS` `f4 80 d3 00`, 45 `REMOTE_USERNAME` `ROOT`, 44 `REMOTE_NODENAME` `SSH_PASSWORD:80.94.95.115`, 49 `TERMINAL` `FTA6741:`, 43 `REMOTE_NODE_ID` (4 bytes), 50 `TIME_STAMP` (8-byte VMS time), 8 `SYSTEM_ID` (6 bytes), 7 `SYSTEM_NAME` `X86VMS`. Packet types are 1 to 282 (`NSA$C_PKT_MAX_CODE 283`) I64 (old probe, no decoder): `record format VAR (2), longest record 32767`; one record, 120 bytes, `02 00 0c 00 04 00 06 00 78 00 00 03 …` = type 2 (MSG_AUDIT), subtype 12, flags 4, 6 packets, size 0x78 = 120 = its length, version 3, then `0c 00 06 00 SECURITY`: the same header as x86. NSADEF again only in SYS$STARLET_C.TLB, with the same `NSA$C_MSG_` codes (`NSA$C_MSG_LOGFAIL 5`, `NSA$C_MSG_LOGIN 6`, `NSA$C_MSG_AUDIT 2`, up to `NSA$C_MSG_MAX_CODE 34`). A one-record journal does not test the decoder; round 2 there will decode it x86 run 3: `762 records consistent, 0 not`, again all adding up. Packet 43 `REMOTE_NODE_ID` is the IPv4 address in network order: `2d 9c 57 92` beside packet 44 `45.156.87.146` I64 (5d24bd2): `decoded by NSAMSGDEF: 1 records consistent, 0 not`, `ok every record's packets add up`: type 2 subtype 12 flags 0004, packets 6 `AUDIT_NAME SECURITY`, 3 `ALARM_NAME SECURITY`, 50 `TIME_STAMP`, 7 `SYSTEM_NAME MYI64`, 8 `SYSTEM_ID` in 4 bytes (`02 04 00 00`; 6 bytes on x86), 254 `LOG_CLOSED` `SYS$COMMON:[SYSMGR]SECURITY.AUDIT$JOURNAL;2` -- the record the audit server writes when it starts a new journal version. **Answered on both**, with I64 showing only that one kind of record: a decoder must take packet lengths from the packet, not from its type |
| 38 | On reopening the operator log, go straight back to the last record read by its RFA (rather than skip from the start) | **yes** | **yes** | probe_logs `--request`, after the marker: `ok reopened at the last record read, by its RFA`, or `FAIL go back to the last record by its RFA` and the status or the record found; and `reading them all took N s` for the first full read. Asked because I64's log holds 4.5 million records (34). Not yet run on either machine x86 run 3 (5d24bd2): `last record's RFA: 0031 0000 01a4`, `ok reopened at the last record read, by its RFA`, `in 0 s`; the first full read of 852 records `took 0 s`. I64, where it matters, not yet run I64 (5d24bd2), two runs: `last record's RFA: c54a 0004 01ba` and `c596 0004 0012`, `ok reopened at the last record read, by its RFA`, `in 0 s`; against `4509460 records … reading them all took 41 s` (then 4510544, 42 s). **Answered on both**: the agent saves the RFA of the last record it sent and goes back to it on each reopen; a full read is for the first start only, if at all |
| 39 | Phase 3 agent on VMS (`build_vms LOGS`, 90 s, both logs on) | builds; starts at the end | builds; starts at the end; 404 | x86, 9a603a6, 11:14: both images compiled and linked; `starting at the end of SYS$SYSROOT:[SYSMGR]OPERATOR.LOG;249 (863 records, 0 s); starting at the end of SYS$COMMON:[SYSMGR]SECURITY.AUDIT$JOURNAL;4 (877 records, 0 s)`; `9 sent, 0 failed attempts, 0 dropped`; `log records: 0 queued` -- neither file gained a record in the 90 s, though the journal grows about one a minute on average (756 at 09:53, 877 at 11:14). I64, 11:15: built; `starting at the end of …OPERATOR.LOG;21 (4522451 records, 42 s)` -- the first collection waited those 42 s -- then `log records: 180 queued`, sent in four payloads that docker-nuc's collector refused, `EXPORT REJECTED, HTTP 404`: it was still running the configuration without a logs pipeline, so those 180 were lost. Metrics unaffected: `9 sent`. Second runs (7a6d07a): x86 11:22, `881 records` in the journal at the start (877 at 11:14) and nothing new in the 80 s; I64 11:23, `4524611 records, 41 s` -- 2160 more than at 11:15 -- and `0 queued` in its 70 s. So between I64's runs about 300 operator-log records a minute were written, in batches: 180 arrived inside one minute of the first run, none inside the second's. Short runs fall between OPCOM's writes; a detached run of 30 minutes is the test. Not yet seen: a log record reaching the collector, the detached run, READALL from VMSOTEL_START |
| 40 | Phase 3 agent detached for an hour, both logs on | **yes**: audit journal | **yes**: operator log | I64, efdb0f4, 12:04–13:03: VMSOTEL_START granted `NOSAME,NETMBX,TMPMBX,WORLD,READALL` -- the READALL scan of VMSOTEL.CONF works. `starting at the end of SYS$SYSROOT:[SYSMGR]OPERATOR.LOG;21 (4533254 records, 41 s); starting at the end of SYS$COMMON:[SYSMGR]SECURITY.AUDIT$JOURNAL;3 (1 records, 0 s)`; stop: `59 collections, 107 sent, 0 failed attempts, 0 dropped`, `log records: 2162 queued, 0 too large` -- 48 log payloads beside 59 metrics ones, all taken, no read error or lost-place line in the hour. Collector: the `REQUEST "vmsotel detached logs test"` typed just after the start arrived as `LogRecord #50`, `Timestamp: 2026-11-01 12:04:40.07` (OPCOM's header, local time converted to UTC; the agent's start line says `12:04:40Z`), `ObservedTimestamp: 12:06:40` (read two minutes later, once OPCOM had written it out), `Body: Message from user IAIN on MYI64` / `_MYI64$FTA841:, vmsotel detached logs test`, `log.file.path SYS$SYSROOT:[SYSMGR]OPERATOR.LOG;21`, `openvms.opcom.user IAIN`, `openvms.opcom.node MYI64`, INFO. The marker was written to the file after priming ended (12:05:21) though typed before it, as OPCOM's batching predicts, so it was not skipped. No audit record arrived: the journal gained none in the hour. x86, 9e6b250, 13:04:58–13:59:34: `starting at the end of SYS$SYSROOT:[SYSMGR]OPERATOR.LOG;249 (869 records, 0 s); starting at the end of SYS$COMMON:[SYSMGR]SECURITY.AUDIT$JOURNAL;4 (1043 records, 0 s)`; stop: `55 collections, 64 sent, 5 failed attempts, 0 dropped`, `log records: 60 queued, 0 too large`. At 13:39:08–13:40:03 five connects to the collector timed out (`connect: timed out after 10000 ms`, backoff 1, 2, 4, 8, 16 s, `1 waiting`); the next try went and nothing was lost -- but nothing in the log said so, hence `export sent again after …` (added after this run). Collector: live SSH brute force decoded in full, e.g. `Timestamp: 2026-11-01 13:16:39.0385964`, observed `13:16:58`, WARN, `Body: Login failure: user SSHD from SSH_PASSWORD:80.94.95.115`, `openvms.audit.type LOGFAIL`, `subtype 5`, `process.pid 63266`, `openvms.process.id 0000F722`, `openvms.process.name SSH$SSH_28423`, `username SSH$SSH`, `status %X00D380F4`, `remote_username SSHD`, `remote_nodename SSH_PASSWORD:80.94.95.115`, `system_name X86VMS`; each attempt is a pair, its subtype 4 twin `Login failure: user SSHD from 80.94.95.115 on FTA6857:` with `username <login>` and `terminal FTA6857:`; the same for `176.53.159.197` at 13:25:21. No password field in any. Between them the two machines have sent both kinds through the agent; each kind has been seen at the collector from one machine only (operator log from I64, audit from x86), the parsers being tested on real records of both. A rotated file: see 41 |
| 41 | The agent follows a new version of each file (rotation) | **yes** | **yes** | x86, e913678, agent started 14:42:10 (`starting at the end of …OPERATOR.LOG;250 (14 records, 0 s); …SECURITY.AUDIT$JOURNAL;5 (63 records, 0 s)`), then at 14:44:05 `REQUEST "vmsotel rotation before"`, `REPLY/LOG`, `REQUEST "vmsotel rotation after"`, `SET AUDIT/SERVER=NEW_LOG`; DIRECTORY: `OPERATOR.LOG;251 0 14:44:05.33`, `SECURITY.AUDIT$JOURNAL;6 0 14:44:05.39`. Agent: `14:45:10Z logs: SYS$COMMON:[SYSMGR]SECURITY.AUDIT$JOURNAL;5 is finished; now reading …;6`, `14:46:10Z logs: SYS$SYSROOT:[SYSMGR]OPERATOR.LOG;250 is finished; now reading …;251` -- the operator log a collection later, after sending what was left in ;250; no `gone` or `lost its place`; `31 collections, 41 sent, 0 failed attempts, 0 dropped`, `log records: 22 queued`. Collector since 14:42: 22 records, by file in order sent `;250 1, JOURNAL;5 3, ;250 1, JOURNAL;6 1, ;251 3, JOURNAL;6 6, ;251 1, JOURNAL;6 6` -- no version after its successor. Each marker once, with OPCOM's time: `vmsotel rotation before` 14:44:05.29 and `Logfile was closed by operator` .31 tagged `;250`; `Logfile has been initialized` .34 and `vmsotel rotation after` .37 tagged `;251`. `before` was observed at 14:44:10, five seconds after it was sent: closing the file made OPCOM write its batch. An earlier attempt (14:06) rotated in the 10 s before the agent's first read, so it simply started at the end of the new, empty ;250 and later sent its `Logfile has been initialized` and `rotation after`, each once -- not a test of the switch. I64, 9e6b250+e913678, agent started 15:17:23 (`OPERATOR.LOG;21 (4575387 records, 41 s)`, `JOURNAL;3 (1 records, 0 s)`); at 15:27:11 the same sequence (`i64 rotation before`/`after`), then `SET HOST 0` with user `VMSOTELTEST` and a wrong password (`User authorization failure`). Agent: `15:28:42Z logs: …SECURITY.AUDIT$JOURNAL;3 is finished; now reading …;4`, `15:29:42Z logs: …OPERATOR.LOG;21 is finished; now reading …;22` -- again the operator log one collection later; no `gone` or `lost its place`; `49 collections, 87 sent, 0 failed attempts, 0 dropped`, `log records: 1631 queued`. DIRECTORY afterwards: `OPERATOR.LOG;22 516 1-NOV-2026 15:27:11.78` (one taken in the same instant OPCOM created it had listed only ;21). Collector since 15:15: `;21 388, JOURNAL;3 1, ;21 1, JOURNAL;4 2, ;22 1239` = 1631. `i64 rotation before` 15:27:11.47 and `Logfile was closed` .47 tagged `;21`; `Logfile has been initialized` .82 and `i64 rotation after` .82 tagged `;22`; each once. The audit server's own records decode: `Change in auditable events: journal …JOURNAL;4`, AUDIT subtype 11, in `;3`; the same naming `;3`, subtype 12, in `;4`. And I64's first audit record through the agent: `Timestamp: 15:27:36.762231`, WARN, `Login failure: user IAIN from MYI64 on RTA1:`, `LOGFAIL`, subtype 6, `process.pid 45422`, `openvms.process.id 0000B16E`, `terminal RTA1:` -- the body names IAIN, who ran SET HOST, not VMSOTELTEST, the name tried: see the next run. **Answered on both** |
| 42 | `descrip.mms` builds the agent with MMS | **yes** | **yes** | x86, 84e758a, 16:39. First `mms/description=descrip.mms clean`: `%MMS-F-BADTARG, Specified target (clean) does not exist in the description file` -- `SHOW PROCESS/PARSE_STYLE` is `Extended`, so DCL passed the target in lower case, and MMS matches target names by case; `CLEAN` worked. The `MMS` run before it, with build_vms's objects in place, recompiled only `logparse.obj` (changed by the pull) and relinked both images: dependencies work. After `CLEAN` (the probes' objects left, the agent's gone), `MMS` compiled all 14 objects -- agent, http, model, procfilter, logparse, otlp_json, platform_posix `/DEFINE=(_SOCKADDR_LEN)`, queue, config, vms_source, vms_logs, agent_tls and http_tls `/DEFINE=(VO_WITH_TLS)`, tls `/POINTER_SIZE=32/DEFINE=(VO_WITH_TLS,VO_EXPECT_OPENSSL_3)` -- linked `vmsotel.exe` and `vmsotel_tls.exe` (with `vmsotel_ssl.opt/OPTIONS`) with no warning, and said `build complete: [.build]vmsotel.exe, vmsotel_tls.exe`. `SHOW LOGICAL/JOB OPENSSL`: `%SHOW-S-NOTRAN` -- `.LAST` removed it. Both images' `--selftest` ended `self-test read everything`. I64, 8797b09 (VSI C V7.4-001): `mms/description=descrip.mms CLEAN` left only the probes' objects; `MMS` compiled the same 14 with the same qualifiers, linked both images with no warning, `build complete: [.build]vmsotel.exe, vmsotel_tls.exe`; `OPENSSL` `%SHOW-S-NOTRAN`; both `--selftest` runs `self-test read everything` (`MYI64, V8.4-2L3, ia64`, 42 processes visible). **Answered on both** |
| 43 | The agent exports over TLS, verifying the collector's certificate | **yes** | **yes** | x86, b767d68, 22:09: docker-nuc's self-signed `collector.crt` (CN vmsotel-test-collector, SAN IP 192.168.0.218) pasted into `[.vmsotel]`; `build_vms RUN`: `TLS through OpenSSL 3.0.21 9 Jun 2026, CA DISK$TOOLS:[CODE.VMSOTEL]collector.crt`, `done: 1 collections, 1 sent, 0 failed attempts, 0 dropped`. The same without `cafile` (22:10, `CA (system default)`): `export failed: TLS certificate: self-signed certificate; retrying in 1000 ms` three times, `stopping with 1 payloads unsent`, 0 sent -- verification decides it, and the agent has no way to skip it. That run ended without its counts, and said `payloads`; a `--cycles` run that gives up now logs `stopping with N exports unsent; they are lost` and the `done:` line (after this run). I64, ce6da8d, 23:01: the same certificate pasted in; `build_vms RUN`: `TLS through OpenSSL 3.0.22 25 Aug 2026, CA DKA800:[CODE.vmsotel]collector.crt` -- a newer OpenSSL than x86's 3.0.21 -- `done: 1 collections, 1 sent, 0 failed attempts, 0 dropped`. Without `cafile`: `TLS certificate: self-signed certificate` three times, then `stopping with 1 export unsent; it is lost` and `done: 1 collections, 0 sent, 3 failed attempts, 1 dropped` -- the fix in 03af5c2 on VMS. **Answered on both** |
| 44 | A clock stepped back does not stall the agent (65e2ac6) | **yes** | **yes** | x86, 132d0c0, detached agent (interval 60) started `23:04:50Z`; at 23:06:31 `SET TIME` to `BACK = f$cvtime("-0-00:02:00.00","ABSOLUTE")` (`show time` 23:04:31), 90 s later forward by the same (`23:08:01`, the true time). Log: `23:04:32Z clock went back 119 s; collecting now` -- a second after the step, 119 because the interval clock is time()'s whole seconds -- with `CLOCK: this system is 120 s behind the collector`, cleared by `23:08:02Z clock now within 2 s of the collector` a second after the step forward. `stopped: 7 collections, 11 sent, 0 failed attempts, 0 dropped` at `23:10:39Z`: about 5 min 49 s of real time, so six on schedule and one at the step, no gap; before 65e2ac6 the step would have held the next collection back by its 120 s. I64, b275dc5, started `23:14:28Z`; `SET TIME` back at 23:15:26 (`BACK = "1-NOV-2026 23:13:26.21"`), forward 90 s later (`23:16:56`). Log: `23:13:26Z clock went back 119 s; collecting now`, `CLOCK: this system is 123 s behind the collector`, `23:16:57Z clock now within 2 s`; then `23:16:59Z CLOCK: … 3 s behind` and `23:17:57Z clock now within 2 s` -- the warning flapping at its 2 s edge, as x86's did at 14:35, since the collector's Date has whole seconds. `stopped: 5 collections, 9 sent, 0 failed attempts, 0 dropped` at `23:18:56Z`, 4 min 28 s after the start: no gap. Also: `starting at the end of …OPERATOR.LOG;22 (100331 records, 2 s)` -- since the rotation (41) the start-up read takes 2 s, not 41. **Answered on both** |
| 45 | The PCSI kit: build, install, run as its own account, remove | **yes** | **yes** (not removed) | x86, 2026-11-02. `build_vms` (6070b5b): `built: vmsotel.exe vmsotel_tls.exe vmsotel_launch.exe`; the source tree still started and stopped with `privileges NOSAME,NETMBX,TMPMBX,WORLD,READALL`, VMSOTEL_RUN.LOG showing exactly those. MAKE_KIT failed twice reading the version (`the kit is ". Rebuild.`): `f$locate(...) .eq. 0` matched every blank line of version.h, since f$locate returns the length, 0, when it finds nothing (3d15b54). Then `ISSINOHO-X86VMS-VMSOTEL-V0001-0-1.PCSI`, 736 blocks, 14 files packaged. The example UIC group [376,*] holds DECnet's server accounts and [360,*] MARIADB, so configure now refuses a group in use (813a39e); [350,1] was free. `PRODUCT INSTALL` to `DISK$X86SYS:[VMS$COMMON.]`, `VMSOTEL$ROOT = X86VMS$DKA0:[SYS0.SYSCOMMON.VMSOTEL.]`; it printed only the POST_INSTALL title (`with helptext` added, 35870c7). `VMSOTEL$CONFIGURE VMSOTEL [350,1] NO`: `user record successfully added`, `authorized NETMBX,TMPMBX`; CONF.DIR and LOG.DIR `[VMSOTEL] (RWE,RWE,,)`, BIN, COM, DOC `(RWE,RWE,RE,RE)`. `VMSOTEL_START`: `vmsotel_launch: process 0001129D started as VMSOTEL`; VMSOTEL_RUN.LOG `User: VMSOTEL`, authorized and process privileges `NETMBX TMPMBX`, rights `VMSOTEL` only -- the persona gave the account's identity and nothing of the starter's. The agent read [CONF], logged to [LOG], `2 sent, 0 failed`; VMSOTEL_STOP's file, made by a privileged process, was read and deleted by the agent. With `logs.opcom = yes` added and configure not rerun: `VMSOTEL.CONF needs READALL, which VMSOTEL is not authorized` and `Run …VMSOTEL$CONFIGURE again`, and the agent `cannot read SYS$MANAGER:OPERATOR.LOG: %RMS-E-FNF` (FNF, not a privilege error, for a directory it cannot read). Configure again: `Account VMSOTEL exists ([350,1])`, `authorized NETMBX,TMPMBX,READALL`; then `starting at the end of …OPERATOR.LOG;251`. Reinstalled over itself, `VMSOTEL$STARTUP` (autostart YES) and `VMSOTEL$SHUTDOWN` started and stopped it (`00:16:32Z stopped: 1 collections, 1 sent`); `PRODUCT REMOVE` deassigned both logicals and left only `[CONF]VMSOTEL.CONF` and `[LOG]`. I64, 88b197e (VSI C V7.4-001): built and packaged as `ISSINOHO-I64VMS-VMSOTEL`, installed (VMSOTEL$ROOT `MYI64$DKA800:[SYS0.SYSCOMMON.VMSOTEL.]`); `VMSOTEL$CONFIGURE VMSOTEL [350,1] NO`: `user record successfully added`, `authorized NETMBX,TMPMBX`; `vmsotel_launch: process 0000C14D started as VMSOTEL`; VMSOTEL_RUN.LOG `User: VMSOTEL`, authorized and process privileges `NETMBX TMPMBX`, rights `VMSOTEL` only; `stopped: 2 collections, 2 sent, 0 failed attempts, 0 dropped`. The build, MAKE_KIT and PRODUCT INSTALL output was not pasted; that the product installed and runs is the evidence. Not yet seen on either: the POST_INSTALL text with `with helptext`. **Answered on both** for install and run; the privilege change, startup/shutdown procedures and removal were run on x86 only |

## Surprises

Anything the probes showed that no question anticipated goes here, with
what it changes in the design.

- **I64: the operator log is 160 MB and still growing fast.**
  `OPERATOR.LOG;21 312425` blocks (17 October), 4 506 208 records,
  growing to 312 500 blocks and 4 507 296 records in about four minutes
  (some 1 100 records). The last message before each run, at
  `09:56:23.82` and `10:01:23.82`, is
  `DECnet event 4.7, circuit down, circuit fault` / `Circuit EIA-0, Line
  synchronization lost`. Design: the agent must start at the end of the
  log, not the beginning, and resume by position (38); a filter for
  repeated events would help. Reported to the owner.
  Cause, found on 2 November 2026 from the agent's own records in
  Loki: DECnet Phase IV (MYI64 is `nonrouting IV`) had circuits on
  three Ethernet ports with no cable. Counting `DECnet event` by
  circuit gave exactly 30 per 5 minutes for each of EIA-0, EIA-1 and
  EWA-0, down (4.7) and up (4.10) alike: each circuit failed and
  restarted every 10 s, all three in step. `NCP SHOW KNOWN CIRCUITS`:
  those three `on -synchronizing`, `Circuit down 127` (the counter
  pegged), no traffic; their lines `Send failure >65534`, `Carrier
  check failed`; LANCP: EIA0 and EWA0 `Link Down`. EWA-1 (device
  EWB0, `Link Up`, TCP/IP's `WE1`) carried all the traffic with no
  circuit down. `NCP SET` and `DEFINE CIRCUIT EIA-0, EIA-1, EWA-0
  STATE OFF` at 21:46: the last DECnet event in Loki is 21:46:19, none
  in the hour after. (EIA-1 is device EIB0, not checked with LANCP.)

- **x86: `SYI$_BOOTTIME` is an hour out after a summer-time change.**
  probe_syi: `BOOTTIME … (2026-10-23 16:48:29 as written)`, `uptime
  703754 s (8 d 03:29)`. SHOW SYSTEM a second later: `Uptime 8
  04:28:06`. The machine booted on 23 October during British Summer
  Time; UK clocks went back on 25 October. BOOTTIME is local time *at
  boot*, so subtracting today's differential (0) makes boot an hour
  late. The remaining ~70 s is probably clock adjustment since boot
  (see the next item), as SHOW SYSTEM's uptime counts ticks. Design:
  boot time cannot be converted with the current differential. Run 2
  repeats it (`8 d 04:39` vs `8 05:38:37`) and shows the rule:
  `SYS$TIMEZONE_RULE  GMT0BST^1,M3.5.0/01,M10.4.0/02` — summer time,
  so the differential was 3600 at boot. Odd detail: `M10.4.0` is the
  *fourth* Sunday of October, not the last (`M10.5.0`); they agree in
  2026, not in years with five October Sundays.
- **x86: the VMS clock is 7–8 s behind the collector.** probe_otlp:
  `clock skew: ours minus collector's = -7 s`; TLS run `-8 s`. Which
  side is wrong is not yet known: check docker-nuc with `timedatectl`.
  If it is VMS, it needs NTP before the agent's timestamps can be
  trusted; the agent should report its skew as a metric.
- **x86: `$DEVICE_SCAN` for `DC$_DISK` returns LD devices.** `LDM0`
  (not mounted) and `LDM2585`, mounted, label `MD2627349A5V`, logical
  name `SYS$MD26273232629V` — the x86 boot memory disk, 89% full.
  SHOW DEVICE D does not list them because their names start with L.
  The agent has to decide whether to report LD volumes; probably yes,
  except this one.
- **Unmounted disks returned empty text items**, which the probe
  printed as a buffer of dots. Fixed in the probe; no design change.
- **The privileges line overflowed DCL**: `%DCL-W-TKNOVF, command
  element is too long`, because `WRITE` of `F$GETJPI(,"CURPRIV")` for a
  fully privileged process is too long. Now `SHOW PROCESS/PRIVILEGES`.
- **x86: `$GETRMI` writes the return length as a longword.** Runs 1–3
  crashed after the first call: the traceback's listing lines (`main
  24842` = source line 196) put the fault at the loop reading
  `rmi_items[1].code`, offset 0x14 from a table address that had become
  0. Run 4 put the return length in a static block between guard bytes:
  `GUARD changed: retlen+2=00 retlen+3=00` on every item, nothing else,
  privileged or not. So `$GETRMI` stores 4 bytes where item_list_3 has
  a word, and a 2-byte return length on the stack loses its neighbour.
  Design: give `$GETRMI` a longword return length. Not yet known
  whether I64 does the same. The other three services wrote words as
  far as their (unguarded) runs show.
- **x86: `RMI$_CPUINTSTK` is negative and falls.** Run 4a:
  `18446744073706407677 → 18446744073706407663`, i.e. −3 143 939 going
  down by 14 in 5 s; 4b by 20. Every other mode rises. It cannot be
  reported as a cumulative sum. Perhaps interrupt time on x86 is
  derived by subtraction and underflows, or it is meant as signed;
  either way interrupt time needs another source, or is dropped.
- **x86: `$GETRMI` state counts are not what MONITOR STATES shows.**
  Run 5: `CUR 2`, `LEF 13 → 12`, `HIB 28 → 29`, `PROCS 39`. MONITOR
  STATES a minute later: `Local Event Flag Wait 13`, `Hibernate 26`,
  `Current Process 1`, total 40, which matches SHOW SYSTEM (26 HIB,
  13 LEF, 1 CUR, 40 lines). So raw `$GETRMI` counts one more CUR and
  two more HIB than MONITOR and SHOW SYSTEM, and `PROCS` is one fewer
  than either. MONITOR evidently corrects the raw counts in a way not
  yet known — perhaps leaving out per-CPU system processes that SHOW
  SYSTEM does not list. Design: `process.state` from raw `$GETRMI`
  would disagree with every VMS tool an administrator checks it
  against. Needs the I64 numbers before choosing.
- **I64: the clone is unreadable without privilege.** In the
  NETMBX/TMPMBX subprocess: `%DCL-E-OPENIN, error opening
  DKA800:[CODE.vmsotel]build_probes.COM; as input`, `-RMS-E-PRV`. The
  same steps worked on x86. Confirmed cause: `CODE.DIR;1  [1,1]` and
  `build_probes.com;1  [1,1]  (RWD,RWD,R,)` — the clone took the owner
  of `[CODE]`, and WORLD has no access. After `SET SECURITY/OWNER=[IAIN]`
  it read `[CYGNET,IAIN]` and the unprivileged run worked. For the
  agent: its install must set owner and protection explicitly.
- **x86: the audit journal's newest records are login failures.** All
  of the last six are type 5 (`NSA$C_MSG_LOGFAIL`), subtypes 4 and 5,
  flags `1c`, naming terminals `FTA6574:`, `FTA6575:`, `FTA6576:` and a
  process `SSH$SSH_…` -- SSH logins failing in a run. Not a finding
  about the agent; reported to the owner (ANALYZE/AUDIT/EVENT=LOGFAIL
  shows who and from where). Run 2, nine hours later, decoded them:
  the journal had grown from 127 to 756 records, and the failures are
  password attempts from public addresses (`SSH_PASSWORD:176.53.159.197`
  as `USER`, `SSH_PASSWORD:80.94.95.115` as `ROOT`). x86's SSH port is
  reachable from the internet and being guessed at continually. Run 3,
  twenty minutes later: 762 records, now also from `80.94.95.116` and
  `45.156.87.146`, all as `ROOT`. Run 4 (10:25): 817 records, and now type 3
  (`NSA$C_MSG_BREAKIN`) records, subtypes 4 and 5, from
  `SSH_PASSWORD:176.53.159.198`: intrusion detection has started
  treating it as a break-in. Their packet 39 (`NSA$C_PKT_PASSWORD`)
  holds `<invalid>`, not the password tried, and USERNAME (56) appears
  twice in one record -- so a decoder cannot treat packet types as
  unique within a record.
- **x86, 2c self-test: the HIB excess varies.** `cur 1 lef 13 hib 29`
  against MONITOR STATES `Hibernate 26`, `Local Event Flag Wait 13`,
  `Current Process 1` a few seconds later: three extra HIB this time,
  two before. Still x86 only. *Answered by T5: kernel threads. A
  process with N of them counts N times, and with `MULTITHREAD 2`
  x86 has SECURITY_SERVER's, ACME_SERVER's and MariaDB's second.*
- **I64: `$GETRMI` state counts match MONITOR STATES exactly.** Second
  sample `LEF 15`, `HIB 26`, `CUR 1`; MONITOR STATES `15`, `26`, `1`;
  SHOW SYSTEM 15 LEF, 26 HIB, 1 CUR, 42 lines. Run 2 again: `CUR 1`,
  `LEF 16`, `HIB 26` = 43 = SHOW SYSTEM's 43, `PROCS 42`. So the extra CUR and two
  HIB on x86 are x86's (2 CPUs, or the x86 port). On both machines
  `PROCS` is one fewer than the total (I64 41 vs 42, x86 39 vs 40), so
  `PROCS` is not "all processes".
- **I64: `RMI$_CPUINTSTK` is an ordinary counter** (`695781`, steady).
  The negative, falling value is x86-only.
- **The collector's own clock shows the skew too.** Each data point
  is stamped with the VMS time and logged with docker-nuc's arrival
  time: x86 `Timestamp: 2026-10-31 20:17:49` logged at `20:17:56.276`
  (7 s); I64 `21:40:44` logged at `21:40:58.391` (14 s). A dashboard
  would place every VMS point that far in the past.
- **`host.name` came from `gethostname`, not `SYI$_NODENAME`.** The
  probe sent `x86vms.issinoho.com` and `myi64.issinoho.com`, the TCP/IP
  names; the design's `SYI$_NODENAME` would send `X86VMS` and `MYI64`.
  See design.md, Resource attributes.
- **Gauges show `StartTimestamp: 1970-01-01`** in the debug output
  because the probe sends none, which OTLP allows for gauges. Not a
  fault; noted so it is not mistaken for one.
- **Settled: the VMS clocks are wrong, not docker-nuc.** 21:57 UTC,
  from the development laptop (`System clock synchronized: yes`,
  `NTP service: active`): three POSTs to the collector gave `laptop
  minus collector: 0 s` each time. So x86 is 7–8 s slow and I64 13–14 s.
  x86 shows no NTP process in SHOW SYSTEM; I64 runs `TCPIP$NTP_1` but
  is not keeping time.
- **The two VMS clocks disagree with each other.** I64 is 13–14 s
  behind the collector (`-14 s`, `-13 s`), x86 7–8 s, so at least one
  VMS clock is wrong whatever docker-nuc says. I64 runs NTP
  (`TCPIP$NTP_1` in SHOW SYSTEM) and is still the further off.
- **I64: uptime shows the same hour.** `uptime 1203734 s (13 d 22:22)`
  against SHOW SYSTEM `Uptime 13 23:22:57`; booted 17 October, in
  summer time. **Answered on both**: `SYI$_BOOTTIME` is local time at
  boot.
- **I64: the system disk's `DVI$_OPCNT` is at 1 868 831 249** after 14
  days, a longword. It passes 2^31 within days (any signed handling
  breaks there) and wraps 2^32 in about 2½ weeks. Widening is needed
  in practice, not just in theory.
- **x86: `time()` ignores a process-level `SYS$TIMEZONE_DIFFERENTIAL`;
  `getenv` does not.** With the logical defined as 3600 in a
  subprocess, `getenv` returned `3600` and probe_syi failed its UTC
  check, while `time()` did not move. Design: the agent's startup
  clock check must translate the differential from `LNM$SYSTEM_TABLE`
  explicitly, not with `getenv`, or a process logical makes it refuse
  to start for nothing. The same run gives `boot time, UTC
  2026-10-23T15:48:29Z` with the summer differential, within about 70 s
  of what SHOW SYSTEM's uptime implies — consistent with the
  summer-time explanation.

## VAX

A third machine, probed for a possible port (not built for): **VAX** =
VAXVMS, a VAXserver 3900 under SIMH, OpenVMS V7.3, Compaq C V6.4-005
(`__DECC_VER 60490005`), TCP/IP Services V5.1, 1 CPU, 64 MB. What its
compiler and library lack was surveyed first by vms-hass (its
`docs/NOTES.md` 15): no 64-bit integer type at all, no `snprintf` or
`vsnprintf`, no `/STANDARD=C99`, no OpenSSL. So the probes were made C89
without 64-bit integers (quadwords are `probe_q`, two longwords, on
every machine; `make check` compiles them with `-std=c89 -Wlong-long
-Werror`), `build_probes.com` got a VAX branch, `probe_rmi` learnt
`RMI$_MODES` and `probe_otlp` a resolver fallback.

Unlike the other two, the VAX was driven from the development machine
over Telnet and FTP with vms-site-config's `tools/vax.py`, files in
`SYS$SYSDEVICE:[WORK.VMSOTEL]`. Runs on **2026-11-10**, all as SYSTEM
with every privilege, except V27, the agent unprivileged. Another session
(vms-hass) was building and running its agent on the same VAX at the
time.

| # | Question | VAX | Evidence / notes |
| --- | --- | --- | --- |
| V1 | The probes build; no LINK warnings | yes, five of six | `built:  probe_syi probe_rmi probe_jpi probe_dvi probe_logs probe_otlp`; `VAX: no OpenSSL; probe_otlp_tls not built`. Two things on the way: `%CC-I-IMPLICITFUNC … "sys$getrmi" is implicitly declared` (VAX's `<starlet.h>` has no prototype; the service links), and with `/DEFINE=_SOCKADDR_LEN` probe_otlp failed to link, `%LINK-W-NUDFSYMS … __BSD44_GETADDRINFO … __BSD44_GAI_STRERROR … __BSD44_FREEADDRINFO` — the check deleted the image. Without the define it links |
| V2 | Quadword arithmetic without a 64-bit type | yes | `quadword check: 12345678901 18446744073709551615 -12345678900 1794268800`: decimal, the largest value, a signed delta and a VMS time to Unix seconds, each compared with its known answer (the check was confirmed to fail on Linux with the borrow broken) |
| V3 | Item-list layout is 12 bytes | yes | `item list entry: 12 bytes, pointers 4 bytes` |
| V4 | `SYI$_` items | all but one | every item accepted except `SYI$_FREE_PAGES  not declared`, as on x86 and I64. `ARCH_NAME "VAX"`, `HW_NAME "VAXserver 3900 Series"`, `VERSION "V7.3"`, `PAGE_SIZE 512`, `MEMSIZE 131072` (pages: 64 MB), `ACTIVECPU_CNT 1`. Sizes as elsewhere: `HW_MODEL` 2 bytes, `CLUSTER_MEMBER` 1, `CLUSTER_NODES` 2, `MAXPROCESSCNT` 2 |
| V5 | `time()` is UTC | not settled | `SYS$TIMEZONE_DIFFERENTIAL 0`, `SYS$TIMEZONE_NAME`, `TZ` and `SYS$TIMEZONE_RULE` all `(undefined)`; `time()` = `$GETTIM` = `2026-11-10T20:06:25Z`, `differential is 0: … cannot tell UTC from local time`. Uptime from `SYI$_BOOTTIME`, `29431 s (0 d 08:10)`, matches SHOW SYSTEM `Uptime  0 08:10:48` |
| V6 | `RMI$_` items: declared, accepted, size | 29 of 38 | Not declared in `<rmidef.h>`: all eight `RMI$_CPU*` and `RMI$_TRANSFLTS`. The other 29 accepted when offered 8 bytes, and wrote all 8 (`len 8: queue 00000001 synch 00000001 iosb 0001 … retlen 0 wrote 8`): the return length is **not written** at all (x86 and I64 write a longword), and no guard byte changed |
| V7 | CPU time by mode | **`RMI$_MODES`** | Laid out as the System Services Reference's `$GETRMI` describes: 4 reserved bytes, then per CPU a packed 33-byte record — CPU ID byte; interrupt (which includes idle), MP synch, kernel, exec, super, user, reserved, idle, longwords of 10 ms ticks since boot. `37 bytes = 4 + 1 x 33`. Idle: `interrupt+idle +500`, `idle +500`, the rest +0, `sum, idle counted once: 500 over 5.00 s = 100.0 per s per active CPU`, and `MONITOR MODES` over the 20 s before gave `Idle Time 99.80` average. With a DCL loop running (supervisor mode): `super +477`, `exec +22`, `kernel +1`, idle +0. With a C `time()` loop (user mode): `user +225`, `exec +148`, `kernel +127`. So the mode order is as documented. Counting idle twice reads 200 per s — the probe's first version took that layout for 100 and was wrong; the check now subtracts idle and fails without it (confirmed on Linux) |
| V8 | Counters and gauges among `RMI$_` items | as elsewhere | 5 s deltas: `FRLIST 94661 → 90775` and `MODLIST 2139 → 4721` move both ways (gauges, pages); `FAULTS +31681`, `PREADS +779`, `PREADIO +110`, `GVALFLTS +1022`, `DZROFLTS +12079`, `DIRIO +42`, `BUFIO +295` (counters); the state counts `COM 1`, `CUR 1`, `LEF 2`, `HIB 15` add to `PROCS 19` |
| V9 | `JPI$_` items; `PPGCNT`+`GPGCNT` against SHOW SYSTEM | all accepted; equal | Every item accepted, `JPI$_VIRTPEAK` included. `SECURITY_SERVER 1282`, `QUEUE_MANAGER 1023`, `AUDIT_SERVER 816`, `TCPIP$FTP_1 812` = SHOW SYSTEM Pages exactly. VAX pages are 512 bytes, so pages and pagelets are the same thing here |
| V10 | Processes visible to a privileged scan | all | `processes returned 19`, `NOPRIV 0` = the 19 in SHOW SYSTEM. Unprivileged not run |
| V11 | Full `$GETJPI` scan cost | under one clock tick | `scan took 0.0 ms`: the two `$GETTIM` readings were equal, so the 19-process scan finished inside one tick of the system clock |
| V12 | `$DEVICE_SCAN` finds the disks of SHOW DEVICE D; `FREEBLOCKS` | yes; close | `4 disks found`, DUA0–DUA3, as SHOW DEVICE D. DUA1 `FREEBLOCKS 2234367` against SHOW DEVICE `2234322` some seconds later, with builds writing; not exact as on x86. `DVI$_VOLSIZE` not declared; the unmounted disks accept every item with zeros |
| V13 | `DVI$_OPCNT` is cumulative | yes | `_VAXVMS$DUA1: 15026 -> 15113 (+87)` over 5 s |
| V14 | TCP and HTTP to the collector | yes, without `getaddrinfo` | `getaddrinfo` fails for a dotted address, either way: `no getaddrinfo, AF_UNSPEC: 11, (no message)`, `AF_INET: 11` — `gai_strerror` returned NULL. `inet_addr` worked: `ok connected through inet_addr/gethostbyname`, `HTTP/1.1 200 OK`, body `{"partialSuccess":{}}`. The collector's own output on docker-nuc was not looked at |
| V15 | Clock against the collector | 16 s fast | `clock skew: ours minus collector's = 16 s` (FAIL beyond 2 s). SHOW SYSTEM lists no NTP process. The agent's skew warning (`CLOCK:`) would fire |
| V16 | The operator log: shared read, format, RFA | yes, yes, yes | `ok open the operator log for shared reading`, `record format VAR (2)`, `267 records`; `ok reopened at the last record read, by its RFA`. As SYSTEM; unprivileged not run |
| V17 | A REQUEST appears in the operator log | **only after 10–12 minutes** | Run 1 sent `REQUEST "vmsotel probe_logs marker 1794341577"` (20:12:57) and saw nothing, open stream or reopened, for 570 s (vax.py's 600 s limit then ended the session). Run 2, whose marker went out at 20:24:56, found the first in the file: `%%%%%%%%%%%  OPCOM  10-NOV-2026 20:12:57.39`, `_TNA34:, vmsotel probe_logs marker 1794341577`; its own marker then did not appear within the 600 s it waited. So OPCOM stamps the message at once but it reaches the file between 9.5 and 12 minutes later. x86 and I64 took minutes (35); the agent's logs would lag by that much here |
| V18 | The audit journal: shared read; records against NSAMSGDEF | yes; fits | `ok open the audit journal for shared reading`, `VAR (2)`, `66 records, 98 to 1956 bytes`, `decoded by NSAMSGDEF: 66 records consistent, 0 not`, the same packet layout as x86 and I64 (types 3, 6, 19, 29, 41, 42, 47, 49, 56, 57, 84, …). The records hold password-hash packets (257–259) from AUTHORIZE changes, so none is quoted here |
| V19 | The agent builds on VAX; no warnings | **yes**, `VMSOTEL.EXE` | 2026-11-11, `build_vms`: `built: vmsotel.exe`, with no compiler message at all, and `VAX: no OpenSSL; vmsotel_tls.exe and vmsotel_launch.exe not built`. The first try failed on `vo_vms_time_to_unix_ns(vo_u64 vms, …)`: `%CC-E-NOTEXPECTING … Found "1"` — Compaq C predefines `vms`, `vax`, `VMS` and `VAX` as 1 in its relaxed mode. The parameter was renamed, and make check's C89 checks now define the four, which fails on the old name (confirmed) |
| V20 | Which socket calls the platform layer can use | `select`, `ioctl` | A compile-and-link test of each: no `<poll.h>` (`%CC-F-NOINCLFILEF`), no `socklen_t` (`%CC-E-BADPARSEDECL`), no `nanosleep`; `fcntl`, `ioctl FIONBIO`, `select`, `getsockopt`, `EINPROGRESS`, `gethostbyname`, `ssize_t` and `gettimeofday` compile and link. Linking proved nothing for `fcntl`: the agent's first exports all failed `fcntl: invalid argument`. A test of the agent's connect on the VAX: `fcntl F_GETFL -> -1 errno 22` on a socket, but `ioctl FIONBIO on -> 0`, then `connect -> -1 errno 36 (operation in progress)`, `select for write -> 1`, `SO_ERROR 0`, and after `FIONBIO off` an HTTP exchange (`recv -> 176: HTTP/1.0 404 Not Found`). To a closed port: `soerr 61 (connection refused)`. To 192.0.2.1: `select … -> 0`, a timeout. So `VO_NET_IOCTL` on VAX |
| V21 | The agent's self-test against SHOW and MONITOR | **yes** | `build_vms SELFTEST`, 00:33: `vax, page size 512`, `CPU modes from RMI$_MODES`, `64-bit values as two longwords`. Uptime `9865 s = 0 02:44:25` against `Uptime 0 02:44:35` ten seconds later; `SYI$_MEMSIZE 131072` = SHOW MEMORY `Total 131072`; `RMI$_FRLIST 92188`, `MODLIST 2638` against `92503`, `2454` a few seconds later; page file `122000` free of `122000`, as SHOW MEMORY/FILES. CPU `idle 99.2%`, `ticks per CPU-second: 100.8`, against MONITOR MODES `Idle Time 99.83`. States `cur 1 lef 3 hib 15` = MONITOR STATES exactly. DUA1 `2224530` free blocks = SHOW DEVICE D exactly. `19 visible, 0 refused` |
| V22 | The agent's exports reach the collector, and the values are right | **yes** | `build_vms RUN`, 00:39: `done: 3 collections, 3 sent, 0 failed attempts, 0 dropped`. In Prometheus on docker-nuc, `host_name="vaxvms.issinoho.com"`: `system_memory_limit_bytes 67108864` (131072 × 512); `system_uptime_seconds 10230`, which is the self-test's 9865 plus the 366 s between the two; `system_cpu_time_seconds_total` idle `9991.84`, user `130.71`, kernel `78.51`, interrupt `22.69`, executive `12.02`, supervisor `5.47`, mpsynch and compat `0` — 10241 s in all against 10230 s of uptime on one CPU, so idle is counted once; filesystem used + free `2052050432` = 4007911 blocks × 512; `vmsotel_clock_skew_seconds 17`; `target_info` `host_type VAXserver 3900 Series`, `os_version V7.3` |
| V23 | The agent warns about the clock | yes | `CLOCK: this system is 17 s ahead of the collector; every timestamp is off by that much -- check NTP`, once, on the first export |
| V24 | `descrip.mms` builds the agent on VAX | **yes**, with `MMS/MACRO=VAX=1` | 2026-11-11, MMS V3.2-01. It has no `.IF` (`%MMS-F-DRVBADPARSE` on `.IF "$(MMS$ARCH_NAME)" .EQS. "VAX"`), predefines no `__VAX__`, and does not expand a macro name built from another (`$(STD_$(MMS$ARCH_NAME))` gave `)`); `MMS$ARCH_NAME` is `VAX`. So the VAX is named by `/MACRO=VAX=1`, and plain `MMS` there stops in `.FIRST`: `vmsotel: on VAX type MMS/MACRO=VAX=1, and only there`, nothing built. With the macro, all twelve objects compiled with no message, `/DEFINE=(_SOCKADDR_LEN)` included — `platform_posix.c` now undefines it on VAX — and `build complete: [.build]vmsotel.exe`, `mms status %X10000001`; that image's self-test read everything. `build_vms` with the same change: `built: vmsotel.exe` |
| V25 | The agent detached, an hour, with processes and logs | **yes** | `VMSOTEL_START` as SYSTEM: `privileges NOSAME,NETMBX,TMPMBX,WORLD,READALL`, and `VMSOTEL_RUN.LOG` shows exactly those four. `process.name = AUDIT_SERVER`, `TCPIP$FTP*`, `process.user = SYSTEM`: in Prometheus AUDIT_SERVER (owner `AUDIT$SERVER`) `395776` bytes = SHOW SYSTEM `773` pages × 512, QUEUE_MANAGER `590848` = `1154`, TCPIP$FTP_1 (owner `TCPIP$FTP`) `493056` = `963`; CPU `0.06`, `1.7`, `1.25` against `0.06`, `1.71`, `1.25` — read in the same second, once the VAX's 16 s lead is allowed for. `VMSOTEL_STOP` after 58 min: `stopped: 117 collections, 125 sent, 10 failed attempts, 0 dropped`, `log records: 19 queued, 0 too large`, `agent exited, status %X00000001`. The ten failures (`no response within 10000 ms`, 07:48–07:53) were the collector's: x86 had 8 in the same 20 minutes; each export was sent again, the queue reached 2 at most, and none was dropped. Charged CPU `0:00:29.71` over the hour, under 1% |
| V26 | The logs reach the collector | **yes**, both | A `REQUEST` marker (OPCOM 07:09:12) was in OPERATOR.LOG by 07:18, as V17 found, and an FTP login as a nonexistent user made a network LOGFAIL; the agent queued 19 log records in the hour. In Grafana's Explore on docker-nuc, Loki, `{service_name="vmsotel", host_name="vaxvms.issinoho.com"}`: the marker, at OPCOM's own time 07:09:12; and with `| openvms_audit_type="LOGFAIL"`, the login failure, remote node `FTP_C0A80083` -- 192.168.0.131, the machine the FTP login came from, in hex. Loki's port is not published on docker-nuc, so this was checked by eye in Grafana, not by query from here |
| V27 | The agent unprivileged | **yes**, as on x86 and I64 | 2026-11-11, a detached process started by SYSTEM with `RUN/DETACHED LOGINOUT /UIC=[200,100] /PRIVILEGES=(NOSAME,NETMBX,TMPMBX)` (the username stays SYSTEM; access goes by the UIC, `[SMITH,IAIN]`, above MAXSYSGROUP 8), so neither the system UIC nor a privilege could stand in. Authorized and process privileges `NETMBX TMPMBX`. Self-test: `self-test read everything`, the system values as in V21, `Processes: 2 visible, 17 refused (NOPRIV)` -- the two in its UIC. Three exports with `process.*` and both logs on: `17 processes could not be read (no WORLD privilege?); only this account's are chosen from`, once; `logs: cannot read SYS$MANAGER:OPERATOR.LOG: %RMS-E-FNF, file not found; cannot read SYS$MANAGER:SECURITY.AUDIT$JOURNAL: %RMS-E-PRV, insufficient privilege or file protection violation`, once; `done: 3 collections, 3 sent, 0 failed attempts, 0 dropped`, `log records: 0 queued`. In Prometheus, only its own process among the chosen. Both files are `(RWED,RWED,RE,)`; OPERATOR.LOG's FNF rather than PRV is presumably RMS moving on through the SYS$MANAGER search list past a directory it cannot read |
| V28 | Persona services on VAX: does `$CREPRC` start LOGINOUT as the account | **yes, with `IMP$M_ASSUME_SECURITY`**; with flags 0, silently not | 2026-11-11, as SYSTEM, a throwaway account VOTEST [370,1] set up as the kit's is (no login class, NETMBX and TMPMBX), removed after. VAX's `<starlet.h>` has the older interface, `$PERSONA_CREATE persona, usrnam, flags` and `$PERSONA_ASSUME persona, flags`, and `<impdef.h>` `IMP$M_ASSUME_SECURITY 0x1`, `_ACCOUNT 0x2`, `_JOB_WIDE 0x4`, `_DEFPRIV 0x8`, `_DEFCLASS 0x10`. The launcher as x86 and I64 run it (flags 0): `vmsotel_launch: process 00000A4B started as VOTEST`, and the process said `username SYSTEM uic [SYSTEM]` with every privilege authorized. With the flags from the command line: `assume flags 0x0` -- `assumed: … user SYSTEM uic [1,4] curpriv FFFFFFFF FFFFFFFF`, process `username SYSTEM`, CMKRNL authorized; `0x1`, `0x3`, `0x7`, `0x1f` -- `assumed: … user VOTEST uic [370,1] curpriv 00000000 00108000`, process `username VOTEST uic [VOTEST]`, `authpriv length 13` (NETMBX,TMPMBX). Going back with `$PERSONA_ASSUME` of `ISS$C_ID_NATURAL`, flags 0, gave `back: … user SYSTEM uic [1,4]` every time. A missing account: `cannot take on the account NOSUCHUSER_X (status %X000182B2)`, `%RMS-E-RNF`. So the launcher passes `IMP$M_ASSUME_SECURITY \| IMP$M_ASSUME_ACCOUNT` on VAX, and checks with `$GETJPI` that it is the account before `$CREPRC`, refusing otherwise. AUTHORIZE's `/GENERATE_PASSWORD` cannot make the account's password without OpenSSL: with its input from a file it asked the terminal, `Enter PRIMARY password:`, and the session hung until vax.py's limit; nothing was created |
| V29 | The kit on VAX: build, install, configure, start, stop | **yes** | 2026-11-11, PCSI V7.3-100 (`PDF support level: 7`). No `/OPTIONS` on PACKAGE, INSTALL or REMOVE, and no `SET PROCESS/PARSE_STYLE` (`%DCL-W-IVKEYW … EXTENDED`), so MAKE_KIT and VMSOTEL$CONFIGURE skip both on VAX, and INSTALL's questions were answered from the procedure (`DEFINE/USER SYS$COMMAND SYS$INPUT`), as vms-hass does. `VMSOTEL.CONF.EXAMPLE` is not an ODS-2 name (FTP's put of it silently made nothing; DIRECTORY `-RMS-F-SYN`), so on VAX the tree holds it as `VMSOTEL.CONF_EXAMPLE`. `build_vms`: `built: vmsotel.exe vmsotel_launch.exe`; `--password` twice: `lengths 32 32, different 1` (not shown). MAKE_KIT: `ISSINOHO-VAXVMS-VMSOTEL-V0001-0-1.PCSI` (288 blocks), SSL3 dependency and VMSOTEL_TLS.EXE commented out. `PRODUCT INSTALL`: `ISSINOHO VAXVMS VMSOTEL V0.1-0 … DISK$OVMSVAXSYS:[VMS$COMMON.]`, `INSTALL operation completed successfully`, `VMSOTEL$ROOT` = `VAXVMS$DUA1:[SYS0.SYSCOMMON.VMSOTEL.]`. `VMSOTEL$CONFIGURE VMSOTEL [360,1] NO`: `Creating account VMSOTEL [360,1]`; AUTHORIZE SHOW: every login class `No access`, `DisCtlY LockPwd`, `Pwdchange: (pre-expired)`, authorized `NETMBX TMPMBX`; CONF and LOG owned by VMSOTEL `(RWE,RWE,,)`. `VMSOTEL_START`: `vmsotel_launch: process 00000C22 started as VMSOTEL`; from SYSTEM, `user VMSOTEL uic [VMSOTEL]`, `authpriv TMPMBX,NETMBX`; VMSOTEL_RUN.LOG: `User: VMSOTEL`, process rights only `VMSOTEL`. The export at 16:37:17 was in Prometheus. `VMSOTEL_STOP`: `stopped: 4 collections, 4 sent, 0 failed attempts, 0 dropped`, `agent exited, status %X00000001`. At boot: `st_5 = "Open Telemetry|SYS$STARTUP:VMSOTEL$STARTUP.COM"` in SYSTARTUP_VMS.COM;7 and `@SYS$STARTUP:VMSOTEL$SHUTDOWN.COM` in SYSHUTDWN.COM;3 (recorded in vms-site-config), and `VMSOTEL$CONFIGURE VMSOTEL "" YES` (`start at boot: YES`, the existing account only updated). With VMSOTEL$ROOT and VMSOTEL$USER deassigned, `@SYS$STARTUP:VMSOTEL$STARTUP` defined both and `started as VMSOTEL, process 00000C68, privileges NETMBX,TMPMBX`; `user VMSOTEL uic [VMSOTEL] authpriv TMPMBX,NETMBX`. Not run: a real reboot. PRODUCT REMOVE: V30 |
| V30 | PRODUCT REMOVE; the kit as base `VMS` | **yes** | 2026-11-11. The family's VAX kits use PCSI base `VMS` (vms-zlib, vms-hass), which the family site maps to "VAX"; MAKE_KIT now writes `ISSINOHO-VMS-VMSOTEL-V0001-0-1.PCSI`. With the agent running: `PRODUCT REMOVE VMSOTEL /BASE_SYSTEM=VAXVMS`, its question answered from the procedure -- `REMOVE operation completed successfully`; VMSOTEL.LOG `stopped: 6 collections, 6 sent, 0 failed attempts, 0 dropped` (VMSOTEL$STARTUP REMOVE ran VMSOTEL_STOP); `VMSOTEL$ROOT after: []  VMSOTEL$USER: []`; `0 items found`; left, owned by VMSOTEL: [CONF]VMSOTEL.CONF and [LOG], the kit's own files and directories deleted. `PRODUCT INSTALL VMSOTEL /BASE_SYSTEM=VMS`: `ISSINOHO VMS VMSOTEL V0.1-0 … Installed`. VMSOTEL$CONFIGURE kept the account (`Account VMSOTEL exists ([360,1])`, `no modifications made to rights database`); `@SYS$STARTUP:VMSOTEL$STARTUP`: `started as VMSOTEL, process 00000C77, privileges NETMBX,TMPMBX`, `user VMSOTEL uic [VMSOTEL] authpriv TMPMBX,NETMBX` |

Not yet run on VAX: any probe without privilege; the agent detached
(`VMSOTEL_START`), with the logs on, or for longer than three exports;
`descrip.mms` (it still asks for `/STANDARD=C99`); the kit.

## Alpha

A fourth machine: **Alpha** = AXPBOX, an AlphaServer DS10L (EV6) under
Charon-AXP, OpenVMS V8.4-2L2, VSI C V7.4-002 (`__DECC_VER 70490002`),
TCP/IP Services V6.0-31, SSL3 3.0.22, MMS V4.0-5, 1 CPU, 4 GB, 8192-byte pages. It
has SSH key login, so it was driven from the development machine with
`tools/vms.sh alpha` (files in `DISK$WORK:[IAIN.VMSOTEL]`), not pasted.
Runs on **2026-11-11**, as IAIN, whose default privileges are all of
them (`Process privileges:` ACNT … WORLD), except A16, unprivileged.
The tree was the commit after 0b94aa6 with the two fixes below; the
probes ran from 0b94aa6 itself. Interactive SSH runs of more than a
minute lost their output (the session ended while the procedure ran
on), so the self-test and exports ran as batch jobs.

| # | Question | Alpha | Evidence / notes |
| --- | --- | --- | --- |
| A1 | The probes build; no LINK warnings | yes, all seven | `built:  probe_syi probe_rmi probe_jpi probe_dvi probe_logs probe_otlp probe_otlp_tls`; `OpenSSL: SYS$LIBRARY:SSL3$LIBSSL_SHR32, SYS$LIBRARY:SSL3$LIBCRYPTO_SHR32, headers SSL3$INCLUDE` |
| A2 | Quadword arithmetic; `__alpha` | yes | `quadword check: 12345678901 18446744073709551615 -12345678900 1794268800`; `built with __VMS, __alpha, __DECC_VER 70490002` |
| A3 | Item-list layout is 12 bytes | yes | `item list entry: 12 bytes, pointers 4 bytes` |
| A4 | `SYI$_` items | all but one | as on the others: `SYI$_FREE_PAGES  not declared`, the rest accepted with the same sizes (`HW_MODEL` 2, `CLUSTER_MEMBER` 1, `CLUSTER_NODES` 2, `MAXPROCESSCNT` 2). `ARCH_NAME "Alpha"`, `HW_NAME "AlphaServer DS10L"`, `PAGE_SIZE 8192`, `MEMSIZE 524288` (4 GB) |
| A5 | `time()` is UTC | not settled | `SYS$TIMEZONE_DIFFERENTIAL 0`, `SYS$TIMEZONE_NAME GMT`, `SYS$TIMEZONE_RULE GMT0BST^1,M3.5.0/01,M10.4.0/02`; `time()` = `$GETTIM` = `2026-11-11T21:00:01Z`, `differential is 0: … cannot tell UTC from local time`. In November GMT is UTC, so this is not settled until a run in summer time |
| A6 | `RMI$_` items: declared, accepted, size | all 38; **`FRLIST` and `MODLIST` longword only** | The eight `CPU*` modes accept 8 bytes (`len 8: … iosb 0001 … retlen 8 wrote 8`). Every other item, `FRLIST` and `MODLIST` included, refuses 8 with `queue 00000014` (SS$_BADPARAM) and takes 4 (`retlen 4`) -- unlike x86 and I64, where those two are quadwords (findings 7). The agent's first self-test stopped on it: `FAIL  read: RMI$_FRLIST: status %X00000014`. Fixed by asking again with 4 bytes on BADPARAM; the stub has the Alpha behaviour under `STUB_RMI_MEM_LONG`, and `make check` runs the self-test with it, which fails without the fix with the same message (confirmed) |
| A7 | CPU time by mode | `RMI$_CPU*` and `RMI$_MODES` both | `8 mode items accepted, sum of deltas 505 over 5.04 s = 100.2 units per second per active CPU`; `RMI$_MODES`: `37 bytes = 4 + 1 x 33`, `100.0 per s per active CPU`, `ok    RMI$_MODES is 10 ms ticks by mode, as documented` |
| A8 | Counters and gauges among `RMI$_` items | as elsewhere | 5 s deltas: `FRLIST 501703 → 502625`, `MODLIST 640 → 614` (gauges); `FAULTS +1354`, `DIRIO +470`, `BUFIO +1332` (counters); `COM`, `CUR 1`, `LEF`, `HIB 17` states |
| A9 | `JPI$_` items; processes visible | all accepted; all | every item accepted; `processes returned 25`, `NOPRIV 0`, `scan took 2.0 ms`. `TCPIP$FTP_1 9056` pagelets in the probe = SHOW SYSTEM `566` pages × 16 |
| A10 | `$DEVICE_SCAN` and `DVI$_` items | yes | `11 disks found`, as SHOW DEVICE D; DKA0 `FREEBLOCKS 3607424` against SHOW DEVICE `3607408`; `DVI$_OPCNT` `_AXPBOX$DKA0: 74719 -> 74844 (+125)` over 5 s |
| A11 | HTTP and TLS to the collector | yes, both | `ok    connected through getaddrinfo, AF_UNSPEC`, `HTTP/1.1 200 OK`, `{"partialSuccess":{}}`; TLS: `OpenSSL OpenSSL 3.0.22 25 Aug 2026`, `negotiated TLSv1.3, TLS_AES_128_GCM_SHA256`, 200 -- certificate not verified, no collector.crt on the Alpha |
| A12 | Clock against the collector | **about 35 s slow**; with NTP, **0 s** | `clock skew: ours minus collector's = -32 s`, then `-42 s` ten seconds later; SHOW TIME against the laptop, 21:02:17 against 21:02:38–21:03:05. No NTP process in SHOW SYSTEM. The agent: `CLOCK: this system is 37 s behind the collector`, once; `vmsotel_clock_skew_seconds -36`. The user then started TCP/IP's NTP (`TCPIP$NTP_1`): at 22:36 its pool server showed `offset +35703.` ms, `reach 3`, `stratum=16`, and probe_otlp still `-36 s` at 22:39; by 22:48 `clock skew: ours minus collector's = 0 s`, `PASS`. It took another 20 minutes to settle (A18) |
| A13 | `build_vms` on Alpha | **yes**, after a fix | The first run took the VAX branch -- `VAX: no OpenSSL; vmsotel_tls.exe not built`, then `%LINK-W-USEUNDEF, undefined symbol RAND_bytes`, and the link check deleted the launcher. `if arch .ne. "VAX"` (from 3fc6bbe) compares integers, and "Alpha", "IA64" and "x86_64" all convert to 0, as "VAX" does, so it would have done the same on x86 and I64. With `.NES.`: `built: vmsotel.exe vmsotel_tls.exe vmsotel_launch.exe`, no messages. On x86 and I64, 2026-11-12, from f93f0d5 in a new tree `USER$ROOT:[IAIN.VMSOTEL]`, by batch job over SSH (`tools/vms.sh x86`, `ia64`): `vmsotel build, X86VMS, OpenVMS E9.2-4 x86_64` and `… MYI64, OpenVMS V8.4-2L3 IA64`, each `OpenSSL: SYS$LIBRARY:SSL3$LIBSSL_SHR32 …`, `built: vmsotel.exe vmsotel_tls.exe vmsotel_launch.exe`, no messages; `self-test read everything`; `build_vms RUN` `done: 3 collections, 3 sent, 0 failed attempts, 0 dropped`, and Prometheus had myi64's three |
| A14 | The agent's self-test against SHOW | **yes** | `self-test read everything`. `alpha, page size 8192`; `SYI$_MEMSIZE 524288` = SHOW MEMORY `4.00` GB; `RMI$_FRLIST 501769` × 8192 = 3.82 GB = SHOW MEMORY `Free 3.82`; page file `124992` pages = SHOW MEMORY/FILES `976.50` MB; uptime `1 10:10:57` against SHOW SYSTEM `1 10:10:59` two seconds later; CPU `ticks per CPU-second: 100.0 (100 expected), 1 CPUs`; DKA500 `1110896` free = SHOW DEVICE D; `Processes: 23 visible, 0 refused` |
| A15 | The agent's exports reach the collector, and the values are right | **yes**, plain HTTP | `build_vms RUN`: `done: 3 collections, 3 sent, 0 failed attempts, 0 dropped`. In Prometheus, `host_name="axpbox.issinoho.com"`, `host_arch="alpha"`, `host_type "AlphaServer DS10L"`, `os_version V8.4-2L2`: `system_memory_limit_bytes 4294967296` = free `4095041536` + used `194633728` + modified `5292032`; `system_uptime_seconds 124056`; CPU modes sum to 124058 s (idle `122786.7`) against that uptime on one CPU, so idle is counted once; DKA0 used + free = 12288000 × 512; DKA500 free `568778752` = 1110896 × 512. TLS run skipped: `needs collector.crt here` |

| A16 | The agent unprivileged | **yes**, as on the other three | 22:42, a detached process started with `RUN/DETACHED SYS$SYSTEM:LOGINOUT /PRIVILEGES=(NOSAME,NETMBX,TMPMBX)`, as IAIN [200,100]: `Authorized privileges: NETMBX TMPMBX`, process privileges the same. The probes: all four `PASS: 0 failures`; the scan `processes returned 3`, `NOPRIV 25` -- its own UIC's; disks and `$GETRMI` all readable. Self-test: `Processes: 2 visible, 23 refused (NOPRIV)`, `self-test read everything`. Three exports with `process.name = AUDIT_SERVER`, `TCPIP$FTP*`, `process.user = IAIN` and both logs on: `23 processes could not be read (no WORLD privilege?); only this account's are chosen from` and `logs: cannot read SYS$MANAGER:OPERATOR.LOG: %RMS-E-FNF, file not found; cannot read SYS$MANAGER:SECURITY.AUDIT$JOURNAL: %RMS-E-PRV`, once each; `done: 3 collections, 3 sent, 0 failed attempts, 0 dropped`, `log records: 0 queued`. In Prometheus, only PIDs 5588 and 5589 (`15D4`, `15D5`), owner IAIN |
| A17 | The agent detached for an hour, with processes and logs | **yes** | `VMSOTEL_START` from the source tree as IAIN, 22:44:40: `vmsotel started, privileges NOSAME,NETMBX,TMPMBX,WORLD,READALL`, `logs: starting at the end of SYS$SYSROOT:[SYSMGR]OPERATOR.LOG;155 (397 records, 0 s); … SECURITY.AUDIT$JOURNAL;11 (35 records, 0 s)`. `process.name = HASS_AGENT`, `AUDIT_SERVER`, `TCPIP$FTP*`, `process.user = SYSTEM`, every 30 s: 16 processes. SHOW SYSTEM at 23:40:55 against Prometheus at 23:41: HASS_AGENT (owner HASS) `735` pages, `00:01:35.17` -- `6021120` = 735 × 8192, `95.14`; AUDIT_SERVER `162`, `0.02` -- `1327104`, `0.02`; TCPIP$FTP_1 `566`, `0.23` -- `4636672`, `0.23`; QUEUE_MANAGER (by user) `179`, `4.47` -- `1466368`, `4.46`, read up to 30 s earlier. `VMSOTEL_STOP` at 23:40:56: `stopped: 113 collections, 114 sent, 1 failed attempts, 0 dropped` (`no response within 10000 ms` at 22:48:50, `sent again after 1 failed attempt over 3 s`), `log records: 1 queued, 0 too large`. One SSH login as a nonexistent user (`vmsotel_nosuch`, 22:45:23) was made to give the audit journal a record. The record reached Loki with OPCOM's own time: the dashboard's Operator log panel, host axpbox, showed `2026-11-11 23:02:32.870 Logfile time stamp` (the user's screenshot, 2026-11-13; docker-nuc's port 3100 is not Loki, so it was looked at in Grafana). The agent's CPU, `00:00:05.63` in 56 minutes, under 0.2% |
| A18 | The clock while NTP settles | **3 to 8 s behind, five times in 20 minutes** | The agent's log, during A17: `22:49:13 CLOCK: this system is 3 s behind the collector`, `22:50:40 clock now within 1 s of the collector`, and the same at 22:52, 22:54, 23:03 (`5 s`), 23:03 (`4 s`) and 23:05 (`8 s`); none after `23:05:40 clock now within 1 s`. At 23:40 ntpq: `*212.132.222.19 … reach 377 … offset +32.592`. So the emulated clock loses seconds faster than NTP first corrects; the agent warned and cleared each time, as designed |
| A19 | The operator log and the audit journal (`build_probes LOGS`) | yes; **the REQUEST reached the file 10–11 minutes late** | 2026-11-12, as IAIN with every privilege. `ok open the operator log for shared reading`, `record format VAR (2)`, `424 records`, `ok reopened at the last record read, by its RFA`. The marker: `sending: REQUEST "vmsotel probe_logs marker 1794467089"`, then `open stream 0 new, reopened 0 new` for 600 s and `FAIL the marker never appeared`. A SEARCH at 07:15:39 found it: `%%%%%%%%%%%  OPCOM  12-NOV-2026 07:04:49.24`, `IAIN_22777, vmsotel probe_logs marker 1794467089`. So, as on VAX (V17), OPCOM stamps a message at once and writes it to the file 10 or more minutes later; the probe's 600 s is too short here, and the agent's records lag by that much. Audit journal: `ok open the audit journal for shared reading`, `VAR (2)`, `35 records, 98 to 1380 bytes`, `decoded by NSAMSGDEF: 35 records consistent, 0 not`, `ok every record's packets add up to its NSA$W_RECORD_SIZE`. 35 is what the agent found at the start of A17 too: the SSH login as a nonexistent user (A17) made no record, though SHOW AUDIT has `Logfailure: batch,dialup,local,remote,network,subprocess,detached` -- presumably VSI OpenSSH refuses a public key for an unknown user before LOGINOUT or ACME is asked (not checked). So A17's one queued log record was the operator log's (its hourly `Logfile time stamp` is the likely one) |
| A20 | The kit: build, install, configure, run as its own account, remove | **yes** | 2026-11-12, as IAIN with every privilege. MAKE_KIT: `ISSINOHO-AXPVMS-VMSOTEL-V0001-0-1.PCSI` (376 KB), `PACKAGE operation completed successfully` -- its first try failed only because LICENSE and docs/operations.md had not been copied to the Alpha. `PRODUCT INSTALL … /OPTIONS=NOCONFIRM`: `cannot validate … not signed`, `installed … DISK$ALPHASYS:[VMS$COMMON.]`, the POST_INSTALL text in full (first seen here), `VMSOTEL$ROOT = AXPBOX$DKA0:[SYS0.SYSCOMMON.VMSOTEL.]`. `VMSOTEL$CONFIGURE VMSOTEL [350,1] NO`: `user record successfully added`; AUTHORIZE: owner `vmsotel agent`, `DisCtlY LockPwd`, every login class `No access`, authorized `NETMBX TMPMBX`; CONF and LOG `[VMSOTEL] (RWE,RWE,,)`, BIN, COM, DOC `(RWE,RWE,RE,RE)`. `VMSOTEL_START`: `vmsotel_launch: process 000019A0 started as VMSOTEL`; VMSOTEL_RUN.LOG `User: VMSOTEL`, authorized and process privileges `NETMBX TMPMBX`, rights `VMSOTEL` only. `VMSOTEL_STOP`: `stopped: 3 collections, 3 sent, 0 failed attempts, 0 dropped`; in Prometheus at 07:16:53, 07:17:53, 07:18:53, uptime `156002`, `156062`, `156122`. `PRODUCT REMOVE`: `removed`; `VMSOTEL$ROOT` and `VMSOTEL$USER` deassigned; left, owned by VMSOTEL, `[VMSOTEL.CONF]VMSOTEL.CONF` and `[VMSOTEL.LOG]`'s two logs, and SYS$MANAGER:VMSOTEL$CONFIG.COM; the account kept, as the POST_INSTALL text says. Not run: start at boot |
| A21 | The agent at boot, for good | **yes**, seen on AXPBOX | 2026-11-13. AXPBOX: SYSTARTUP_VMS.COM;42 `st_10 = "Open Telemetry|SYS$STARTUP:VMSOTEL$STARTUP.COM"` and SYSHUTDWN.COM;9 `@SYS$STARTUP:VMSOTEL$SHUTDOWN.COM` (recorded in vms-site-config 2bd8eb6); the kit reinstalled; VMSOTEL.CONF given `logs.opcom`, `logs.audit` and `process.name` OPCOM, AUDIT_SERVER, VMSOTEL, as on MYI64; `VMSOTEL$CONFIGURE VMSOTEL "" YES`: `authorized NETMBX,TMPMBX,WORLD,READALL (start at boot: YES)`; `@SYS$STARTUP:VMSOTEL$STARTUP`: `vmsotel_launch: process 000021C7 started as VMSOTEL`, `privileges NETMBX,TMPMBX,WORLD,READALL`; `logs: starting at the end of …OPERATOR.LOG;155 (506 records, 0 s); … SECURITY.AUDIT$JOURNAL;11 (38 records, 0 s)`. MYI64, where the kit had stayed installed since finding 45 with SYSTARTUP's `st_52` but `vmsotel_autostart == "NO"`: its agent had died unlogged at a reboot, so it had been absent from the dashboard. `VMSOTEL$CONFIGURE VMSOTEL "" YES` and VMSOTEL$STARTUP: `process 000036F6 started as VMSOTEL`. At 09:42 Prometheus had an export from each of x86vms, vaxvms, myi64 and axpbox within the minute. **AXPBOX rebooted by the user, 16:40–16:44:** SYSHUTDWN's VMSOTEL$SHUTDOWN stopped the agent cleanly (`16:40:00Z stopped: 361 collections, 369 sent, 5 failed attempts, 0 dropped`); booted 16:44:17; SYSTARTUP's `st_10` started it at 16:44:37 as VMSOTEL, TLS to 4319, reading the new `OPERATOR.LOG;156`; Prometheus had its exports with `system_uptime_seconds 80`. MYI64 has not been rebooted since |
| A22 | A TLS export verified against collector.crt | **yes** | 2026-11-13. collector.crt from the I64 clone (`SYS$SYSDEVICE:[CODE.vmsotel]collector.crt;2`, 1-Nov-2026), checked first against what port 4319 serves: `CN=vmsotel-test-collector`, SAN `IP Address:192.168.0.218`, `notAfter=Jan 29 20:16:18 2027 GMT`, SHA-256 `C3:D9:D9:BF:…:29:77` on both. `build_vms RUN`: `vmsotel_tls, TLS to 192.168.0.218:4319, verified against DISK$WORK:[IAIN.vmsotel]collector.crt`, `TLS through OpenSSL 3.0.22 25 Aug 2026`, `done: 1 collections, 1 sent, 0 failed attempts, 0 dropped`. The same on x86 (`OpenSSL 3.0.21 9 Jun 2026`) and I64 from f93f0d5's tree. A refusal without the certificate was not run here (findings 43 has it on x86 and I64). Then the agents installed at boot (A21), on AXPBOX and MYI64: the certificate copied to `VMSOTEL$ROOT:[CONF]COLLECTOR.CRT` (`[VMSOTEL] (RWED,RWED,,)`), a new VMSOTEL.CONF with `port = 4319`, `tls = yes`, `cafile = VMSOTEL$ROOT:[CONF]COLLECTOR.CRT` and the old version's security, then VMSOTEL_STOP (`stopped: 59 collections, 60 sent, 0 failed attempts, 0 dropped` on AXPBOX, `80 … 81 sent, 0 failed` on MYI64) and VMSOTEL_START: `vmsotel_run: …VMSOTEL_TLS.EXE as VMSOTEL`, `starting: https://192.168.0.218:4319/v1/metrics`, `TLS through OpenSSL 3.0.22 25 Aug 2026, CA VMSOTEL$ROOT:[CONF]COLLECTOR.CRT`; three exports from each in Prometheus in the next three minutes. X86VMS the same, with `VMSOTEL$CONFIGURE VMSOTEL "" YES` first (its autostart was NO too) and SYSHUTDWN.COM;7: its agent of 2 November `stopped: 15279 collections, 15611 sent, 270 failed attempts, 0 dropped`, `log records: 2473 queued`; then `TLS through OpenSSL 3.0.21 9 Jun 2026, CA VMSOTEL$ROOT:[CONF]COLLECTOR.CRT`. Configure, run while that agent was running, printed `%SET-E-READERR, error reading VMSOTEL$ROOT:[LOG]VMSOTEL_RUN.LOG;6 -SYSTEM-W-ACCONFLICT`: it cannot set the security of the log the agent holds open. It went on and finished (`start at boot: YES`); the log's security was already right. Not changed: configure is meant to be run with the agent stopped, but does not say so. At 11:10 all four machines' exports were in Prometheus within 20 seconds |
| A23 | `descrip.mms` builds the agent on Alpha | **yes** | 2026-11-13. `%MMS-I-IDENT, MMS V4.0-5` (DECset V13.0-3; installed after the family's Alpha inventory of 8 November, which said there was none, and which these findings had repeated). `MMS CLEAN`, then `MMS`: `build complete: [.build]vmsotel.exe, [.build]vmsotel_tls.exe, [.build]vmsotel_launch.exe`, `mms status %X10000001`; that image's `--selftest`: `vmsotel self-test: AXPBOX, V8.4-2L2, alpha, page size 8192`, `self-test read everything` |

Floating point: Alpha's C defaults to G_FLOAT, not IEEE. The agent uses
`double` only for the self-test's printed percentages and rates, which
came out right (A14), and the encoder does no floating point, so no
`/FLOAT` qualifier was added.

Not yet run on Alpha: TLS refused without the certificate;
an audit record sent (none was made in A17).

## Field tests

[Edwin Thornber](https://www.edwinthornber.com), an outside tester, ran
the released v0.1.0 x86-64 kit on three nodes,
17–24 November 2026: ESXI2 (E9.2-4) and ESXI1 (V9.2-3) under VMware
ESXi 8.0.3, itself nested in KVM, and node1 (V9.2-3) directly on KVM,
each as its own account with NETMBX and TMPMBX, on plain HTTP for a day
and then on verified TLS for about 30 hours, to a Podman copy of
`collector/grafana/`. What passed, on all three: the kit installed and
ran; no memory growth or quota use; a clean stop through SHUTDOWN.COM
and a start from SYSTARTUP, twice each -- the first boot start and
SHUTDOWN stop of the kit seen on x86; refused certificates from an
unknown CA, for the wrong address, expired and not yet valid, with
nothing sent, while the right one connected; every TLS export in
Prometheus, one a minute. On TLS the agent used about 0.3 s of CPU an
export against 0.06 s on plain HTTP (a new `SSL_CTX` and a full
handshake each time; not profiled). The rows are what they found that
needed a change; the evidence is theirs, quoted from their reports,
except where a row says it was checked here.

| # | Question | Result | Evidence / notes |
| --- | --- | --- | --- |
| T1 | The kit says which SSL3 it needs | **no**, in v0.1.0 | node1, SSL3 V3.0-18: `PRODUCT INSTALL` worked, then `VMSOTEL$CONFIGURE` failed: `%DCL-W-ACTIMAGE, error activating image SSL3$LIBSSL_SHR32`, `-SYSTEM-F-SHRIDMISMAT, ident mismatch with shareable image`. The v0.1.0 x86 images ask `(LESS/EQUAL, 3., 21.)` of both SSL3 images; V3.0-18's have minor id 18, V3.0-22's 22. Here: x86's 13 November build asks 3.21, the Alpha's `minor id: %X'000016'` (22); both machines now have `SSL 3.0-22`. Fixed: MAKE_KIT reads the installed `SSL3$LIBSSL_SHR32`'s ident, which BUILD_VMS has just linked against, and writes `software VSI X86VMS SSL3 version minimum V3.0-22 ;` (x86, 2026-11-24: `MAKE_KIT: needs SSL3 V3.0-22 or later`, `PACKAGE operation completed successfully`, the relinked image `(LESS/EQUAL, 3., 22.)`); the Alpha's 0.1.1 kit the same, `software VSI AXPVMS SSL3 version minimum V3.0-22 ;`. PCSI honours it: on x86, a throwaway product with `version minimum V3.0-99` was refused against V3.0-22 -- `%PCSI-W-SFTREF, product ISSINOHO X86VMS VOSSLTEST V1.0 references product VSI X86VMS SSL3`, `%PCSIUI-E-SWREFUNSAT, one or more software references cannot be satisfied` -- and with `V3.0-22` it installed (then removed). No machine here has an SSL3 older than its kit, so the real kit has not been refused |
| T2 | Configure fails cleanly when it cannot make a password | **partly**, in v0.1.0 | node1, as T1: the right outcome after six DCL errors from the procedure, `%DCL-E-OPENIN … VMSOTEL$CONFIGURE.TMP`, `%DCL-W-UNDFIL` twice, `%DELETE-W-SEARCHFAIL`, `%DCL-W-UNDSYM … \PASSWORD\`, `%DCL-E-INVIFNEST`. It opened the work file without checking that the image ran. Fixed: `password = ""` first, `$STATUS` checked, `OPEN/ERROR=`. Checked here (x86, 2026-11-24) with the block run alone against a missing image: only `%DCL-W-ACTIMAGE … -CLI-E-IMAGEFNF` and `VMSOTEL$CONFIGURE: could not make a password` |
| T3 | `VMSOTEL --SELFTEST`, as the README had it, runs the self-test | **not** with PARSE_STYLE EXTENDED, in v0.1.0 | node1, SYSTEM `PARSE_STYLE_PERM EXTENDED`: the usage text; `VMSOTEL "--selftest"`: `self-test read everything`. The argument arrives as typed, and `strcmp` wanted lower case. Fixed: option names matched in either case. x86, 2026-11-24, after `SET PROCESS/PARSE_STYLE=EXTENDED`: `vmsotel --VERSION` gives `vmsotel 0.1.0`, `vmsotel --SELFTEST` `self-test read everything`; the Alpha's 0.1.1 build the same (`vmsotel 0.1.1`, `self-test read everything`); `make check` runs both spellings, and fails without the fix (confirmed) |
| T4 | `system.uptime` matches SHOW SYSTEM | **only if the clock never moved after boot** | node1 boots 2 h slow (its VM clock is UTC, read as local time), and NTP steps it: `BOOTTIME 20-NOV-2026 07:17:50.00`, 2 h early; `system_uptime_seconds 40380` against `Uptime  0 09:12:17`; the same with the agent started from SYSTARTUP before the step (`7425` about 225 s after boot). ESXI2, after host suspends of 10 h 29 min in all: `200834` against `Uptime 1 21:18:30` (163110 s). ESXI1 after SET TIME 41 h forward: `195325` against `Uptime 0 12:50:59`; just before, `46319` against the same. SET TIME left BOOTTIME as it was. Documented (`docs/operations.md`, design "Counters"); no code change, as there is no unprivileged tick count |
| T5 | What x86's extra HIB in `system.process.count` are (Surprises: "the HIB excess varies") | **kernel threads** | ESXI2, `MULTITHREAD 4`: `SECURITY_SERVER state=HIB kt_count=4`, `ACME_SERVER state=HIB kt_count=3`, every other process 1; MONITOR STATES `LEF 5 HIB 21 CUR 1` = 27 against the export's `hib 25 lef 6 cur 1`. ESXI1, `MULTITHREAD 2`: both `kt_count=2`, HIB MONITOR's plus 2. Checked here (x86, 2026-11-24, with WORLD): `MULTITHREAD 2`, `SECURITY_SERVER`, `ACME_SERVER` and `MARIADBD_3306` `kt_count=2`, `extra kernel threads 3`; the self-test then `com 1  cur 2  lef 17  hib 36` = 56 against `Processes: 53 visible`. So the state counts are of threads. I64's counts equal MONITOR (Surprises). Documented; the series kept as it is |
| T6 | Samples sent before NTP steps a wrong boot clock reach the backend | **no**, and the agent counts them sent | node1, two cold boots: `CLOCK: this system is 7201 s behind the collector`, three exports stamped 2 h old; Prometheus `err="too old sample"` (out-of-order window 30 m), the collector `HTTP Status Code 500", "dropped_items": 44`; one sample after the step, `clock now within 1 s of the collector` and Prometheus takes it. `vmsotel_exports_total` `sent 80, failed 0` included the three. The collector answers before it exports, so the agent cannot know. Documented: "sent" means the collector took it |
| T7 | The log keeps warning while the clock is out | **once only**, in v0.1.0 | ESXI1: `CLOCK: this system is 4 s ahead of the collector`, then nothing while it drifted to 2743 s ahead; from 10 min ahead Prometheus refused everything (`out of bounds: timestamp is too far in the future`, HTTP 400), about 19 h, while the agent stopped with `1593 collections, 1593 sent, 0 failed attempts`. 41 h slow: every export refused, one CLOCK line. Fixed: warned again whenever the error doubles and hourly while it lasts, and past 5 minutes the line says a backend may refuse the samples; `make check` has a drifting clock (4, 9, 20, 25, 400 s: warned at 4, 9, 20 and 400), which fails without the fix (confirmed) |
| T8 | One node's refused samples leave other nodes' alone, in `collector/grafana/` | **no** | The collector's 5 s batch joined node1's too-old export to ESXI2's: `"dropped_items": 93`, about twice one node's 44, and ESXI2's `12:11:32` sample is the only gap in its hour. Prometheus refuses the whole request. Fixed: no batch processor -- each agent sends one request an interval anyway. On docker-nuc, 2026-11-24 21:43Z: `otelcol validate` passed it (and refused a copy naming an unknown processor: `references processor "nosuch" which is not configured`); `docker compose up -d` recreated the stack, every container `always`, `Everything is ready`; by 21:45 x86vms, vaxvms and axpbox had each reported since, 15 samples (VAX 14) in the last 15 minutes, and no `Exporting failed` in the collector's log. A node with a bad clock was not staged against it |

Also from the same round: under Podman 4.9.3 on Ubuntu 24.04,
`podman-restart.service` starts only `restart-policy=always`
containers, so the stack's `unless-stopped` left it down after a
reboot; `compose.yaml` now says `always` (with it, the stack was back 8 s
after the host's reboot on their machine). Not changed yet: `TYPE/TAIL`
cannot read `VMSOTEL.LOG` (plain TYPE can); the TLS CPU above.

**0.1.1 over 0.1.0, in place** (2026-11-24, kits from bad0d53 built in a
clean `git archive` tree on each machine). x86, the Alpha and VAX each
ran the README's upgrade: `VMSOTEL_STOP`, then `PRODUCT INSTALL`
(`%PCSI-I-FORCEDUPG, product ISSINOHO X86VMS VMSOTEL V0.1-0 implicitly
removed`; the same for AXPVMS and VMS), then `VMSOTEL$CONFIGURE VMSOTEL ""
YES` (`Account VMSOTEL exists ([350,1])`, `start at boot: YES`; VAX
`[360,1]`), then `VMSOTEL$STARTUP`: `vmsotel_launch: process 0004582E
started as VMSOTEL` (x86), `000024C1` (Alpha), `00005E95` (VAX). The old
agents' last lines: `stopped: 16549 collections, 16890 sent, 406 failed
attempts, 4 dropped` (x86), `5017 … 5104 sent, 195 failed attempts, 2
dropped` (Alpha), `13323 … 13323 sent, 273 failed attempts, 0 dropped`
(VAX). The new ones: `vmsotel 0.1.1 starting: https://192.168.0.218:4319`
with `TLS through OpenSSL 3.0.22 25 Aug 2026` on x86 and the Alpha, and
`http://…:4318` on VAX. At 23:03:58 Prometheus had `service_version
0.1.1` from x86vms, axpbox and vaxvms, each with samples in the last
minute and `vmsotel_exports_total` failed 0, dropped 0. PCSI on x86 left
its recovery directory, `DISK$X86SYS:[PCSI$UNDO_001]`. I64 was down, so
its 0.1.1 kit is not built yet.

### Second round: v0.1.1

Edwin Thornber ran the released v0.1.1 x86-64 kit (be9a65c) on the same
three nodes, 25-29 November 2026, on TLS throughout. The report and its
quotes are theirs; nothing here was repeated on our machines except where
a line says so. All four tests passed:

- **Upgrade over 0.1.0 in place**, all three: the old agent stopped with 0
  failed and 0 dropped (`3708 collections, 3708 sent` on ESXI2), the
  account, `VMSOTEL.CONF` and `COLLECTOR.CRT` were kept (same file IDs),
  and each `system_uptime_seconds` stayed one series. No
  `%PCSI-I-FORCEDUPG` on any of them: PCSI listed V0.1-0 for removal and
  V0.1-1 for installation. `VMSOTEL$CONFIGURE` rewrites the account with
  the same values, so where UAF changes are audited it raises a `System
  UAF record modification` alarm (ESXI1, node1).
- **Stop and boot with TLS**: ESXI1 twice, ESXI2 once, node1 warm and
  cold. Clean stops, `agent exited, status %X00000001`, 0 failed and 0
  dropped; the boot started the agent 49-61 s after BOOTTIME.
- **PRODUCT REMOVE**, ESXI2 and node1: the agent stopped cleanly, the
  kit's 14 files, both logicals and the process gone, and what README.VMS
  says is kept, kept. It also leaves `COLLECTOR.CRT` and the directories
  `[VMSOTEL]`, `[.CONF]` and `[.LOG]`, which README.VMS did not name
  (it does now).
- **The SSL3 refusal** (T1), on node1 with V3.0-21: `%PCSI-W-SFTREF`,
  `%PCSIUI-E-SWREFUNSAT`, `%PCSIUI-E-ABORT`, nothing changed, and no
  override offered. SFTREF says SSL3 "is not installed" and does not name
  V3.0-22. The upgrade as documented had already stopped the agent by
  then, so nothing ran until it was started by hand. **But** if the
  source directory also holds a suitable SSL3 kit, PCSI installs that
  too, system-wide, without asking, instead of refusing: seen on node1
  with vms-vupdate 0.1.1's kit beside SSL3 V3.0-22's, first named after
  `Execution phase starting`. Not repeated with vmsotel's kit. Documented.

The 0.1.0 findings, retested:

- **T3**: `--SELFTEST` unquoted under PARSE_STYLE EXTENDED works on all
  three. **T2** is no longer reachable there: PCSI refuses the kit first.
- **T7**: the hourly repeat (ESXI1, 45-47 s slow, every hour at :17:18)
  and the past-5-minutes wording (node1's cold boot, `7202 s behind`)
  both seen. The doubling has not been: ESXI1's error grew only from
  45 to 69 s. **Open**; ESXI1's agent is left running for it.
- **T8**: at node1's cold boot
  Prometheus refused node1's four 2 h old requests (`too old sample`;
  `dropped_items` 44, 45, 45, 45, and `send_failed_metric_points` 0 to
  179, exactly those) while ESXI2, sending 1.5-3.7 s after each, and
  ESXI1 lost nothing. node1's agent counted all ten as sent, as T6 says.
- T4 was seen again at the same boot: uptime 7791 s against 10 min 21 s.

Memory, page-file and quota figures were unchanged over 48 h (ESXI2,
ESXI1) and 26 h (node1). Also seen:

- node1 sent twice in 3 s when NTP stepped it 2 h forward
  (17:35:01.8 and 17:35:04.1 UTC). By the code, that is the next
  collection coming due early, as the agent's deadlines follow the wall
  clock (44); harmless.
- A running otelcol keeps its old `otelcol.yaml` after `git pull` until it
  is restarted (a single-file bind mount). Documented.
- vmsotel uses 0.72 % of a CPU on ESXI2 (4 vCPUs, E9.2-4) against
  0.48-0.52 % on the other two, at the same 1.34 I/Os a second. Cause
  not known.
- `TYPE/TAIL` on `VMSOTEL.LOG` still fails (`-RMS-F-ORG`); the TLS CPU is
  unchanged.

Still to come from this round: a reinstall after PRODUCT REMOVE (done in
the third round), and the doubling warning.

### Third round: the reinstall

Edwin Thornber reinstalled the v0.1.1 x86-64 kit (be9a65c) where it had
been removed, on ESXI2 (E9.2-4) and node1 (V9.2-3), 6-8 December 2026.
It passed, with one finding:

- The kept `VMSOTEL.CONF`, `COLLECTOR.CRT` and account were used, and the
  agent appended to the kept `VMSOTEL.LOG` (the same file). It sent over
  TLS to 4319 with `service_version 0.1.1`; the collector showed no
  failed exports from either node.
- **Finding**: `VMSOTEL_START` said `vmsotel: no account. Run
  @VMSOTEL$ROOT:[COM]VMSOTEL$CONFIGURE once, as SYSTEM; it creates the
  account and defines VMSOTEL$USER.`, though the account and
  `SYS$MANAGER:VMSOTEL$CONFIG.COM` were both kept. PRODUCT REMOVE
  deassigns `VMSOTEL$USER` and the post-install defined only
  `VMSOTEL$ROOT`. `@SYS$STARTUP:VMSOTEL$STARTUP` with no parameter
  defined it again and started the agent. vms-hass 0.1.4 had the same
  finding (`HASS$USER`).

  Fixed after 0.1.1: `VMSOTEL$STARTUP INSTALL`, which the post-install
  runs, now also defines `VMSOTEL$USER` from the kept settings (it still
  starts nothing), and `VMSOTEL_START`, finding the settings but not the
  logical name, names `@SYS$STARTUP:VMSOTEL$STARTUP` instead of
  `VMSOTEL$CONFIGURE`.

  Run on x86 (E9.2-4), 2026-12-09, with a kit built from the fix
  (still version 0.1.1), in one batch job as IAIN. `PRODUCT REMOVE` with
  the agent running: `stopped: 5635 collections, 5733 sent, 534 failed
  attempts, 0 dropped`, `ROOT after remove: [] USER: []`,
  `VMSOTEL$CONFIG.COM;7` kept. `PRODUCT INSTALL` from the new kit: `ROOT
  after install: [X86VMS$DKA0:[SYS0.SYSCOMMON.VMSOTEL.]] USER: [VMSOTEL]`,
  and no VMSOTEL process: the post-install starts nothing. `VMSOTEL_START`
  then: `process 00003088 started as VMSOTEL`. Stopped, with
  `VMSOTEL$USER` deassigned by hand, `VMSOTEL_START` said `VMSOTEL$USER is
  not defined, though SYS$MANAGER:VMSOTEL$CONFIG.COM names the account.
  Run @SYS$STARTUP:VMSOTEL$STARTUP to define it.`, `$STATUS`
  `%X10000002`; `@SYS$STARTUP:VMSOTEL$STARTUP` then defined it and
  `started as VMSOTEL, process 0000308A`. Prometheus had x86's samples
  43 s old afterwards. Not run: I64, the Alpha, VAX.

Still watched: the T7 doubling warning on ESXI1, expected about
18 December (since moved to about 4 January; see the fourth round).

**0.1.2 over 0.1.1, in place** (2026-12-09, kits from afd7ec0 built in a
clean `git archive` tree on each machine). x86 and the Alpha each built
(`built: vmsotel.exe vmsotel_tls.exe vmsotel_launch.exe`, `vmsotel
0.1.2`; `MAKE_KIT: needs SSL3 V3.0-22 or later`) and ran the README's
upgrade in one batch job: `VMSOTEL_STOP`, `PRODUCT INSTALL` (PCSI listed
V0.1-1 for removal and V0.1-2 for installation), `VMSOTEL$CONFIGURE
VMSOTEL "" YES` (`Account VMSOTEL exists ([350,1])`, `start at boot:
YES`), `VMSOTEL$STARTUP`: `process 00003136 started as VMSOTEL` (x86),
`00004D57` (Alpha). The old agents' last lines: `stopped: 42
collections, 43 sent, 9 failed attempts, 0 dropped` (x86, the one
started in the reinstall test above), `11716 … 11766 sent, 1137 failed
attempts, 161 dropped` (Alpha). The new ones: `vmsotel 0.1.2 starting:
https://192.168.0.218:4319/v1/metrics` with `TLS through OpenSSL 3.0.22
25 Aug 2026`. Prometheus then had `service_version 0.1.2` in
`target_info` from both, samples 4-5 s old, and `sent` rising. The kits
are 401408 bytes (x86) and 393216 (Alpha), as 0.1.1's were. x86 still
times out on an export now and then (`no response within 10000 ms`,
sent again a second later; 534 such retries in the 0.1.1 agent's four
days), as it did before 0.1.2. I64 is still unreachable.

The VAX the same evening, once its expired SYSTEM password had been
reset: `built: vmsotel.exe vmsotel_launch.exe` (`VAX: no OpenSSL;
vmsotel_tls.exe not built`), `vmsotel 0.1.2`, `MAKE_KIT: kit
SYS$SYSDEVICE:[WORK.VMSOTEL.KIT_VAX]ISSINOHO-VMS-VMSOTEL-V0001-2-1.PCSI`
(304 blocks, 155648 bytes as 0.1.1's). The same upgrade, PCSI's
questions answered from the procedure: `The following product has been
installed: ISSINOHO VMS VMSOTEL V0.1-2`, `removed: … V0.1-1`,
`%PCSIUI-I-SUCINSTALL`. A third answer line was one too many and DCL
skipped it (`%DCL-W-SKPDAT`), which is the `$STATUS` %X00038120 seen
after it. Configure: `Account VMSOTEL exists ([360,1])`, `start at
boot: YES`; `process 00005524 started as VMSOTEL`, privileges
`NETMBX,TMPMBX`. The old agent's last line: `stopped: 11801
collections, 11652 sent, 1552 failed attempts, 149 dropped`; the new
one: `vmsotel 0.1.2 starting: http://192.168.0.218:4318/v1/metrics`.
Prometheus then had `service_version 0.1.2` from vaxvms too, its latest
sample 56 s old.

### Fourth round: 0.1.2, removed and reinstalled

Edwin Thornber ran the released v0.1.2 x86-64 kit (cb23511) on the two
nodes where the reinstall had failed, ESXI2 (E9.2-4) and node1 (V9.2-3),
11 December 2026 (issues #2 and #3). Passed on both:

- **Upgrade from 0.1.1**, in the README's order: `VMSOTEL.CONF`,
  `COLLECTOR.CRT` and `VMSOTEL.LOG` kept with the same file IDs;
  `stopped: 7517 collections, 7517 sent, 0 failed attempts, 0 dropped`
  (node1 7425); the collector saw `service_version=0.1.2`.
- **PRODUCT REMOVE**: the agent stopped cleanly, both logical names gone,
  the kept files still there.
- **Reinstall**: straight after PRODUCT INSTALL, `"VMSOTEL$USER" [exec] =
  "VMSOTEL"` and no agent running; `VMSOTEL_START` alone then gave
  `process 00002530 started as VMSOTEL` (node1 `00006220`). Issue #1's fix
  works where the fault was found.

On node1, `VMSOTEL$CONFIGURE`'s rewrite of the account raised the audit
server's `System UAF record modification` alarm with every value
unchanged, as the README warns.

**Finding** (#3): on ESXI2 `VMSOTEL_STOP` printed `%SET-F-SEARCHFAIL,
error searching for ...VMSOTEL.STOP; -RMS-E-FNF` at both stops, by hand
(0.1.1) and inside PRODUCT REMOVE (0.1.2); never on node1 (2 stops) or
ESXI1 (1). Every stop was clean. Edwin's guess, not tested there: the agent
deletes the stop file between the procedure's CREATE and its SET
FILE/PROTECTION.

Fixed after 0.1.2: `VMSOTEL_STOP` sets the protection with
`CREATE/PROTECTION`, so nothing touches the file after it exists. The DCL
alone was run on x86 and the Alpha, 2026-12-12, in a batch job as IAIN:
CREATE, DELETE, SET FILE gives the same `%SET-F-SEARCHFAIL ... -RMS-E-FNF`;
`CREATE/PROTECTION` gives `%X00000001` and `(RWED,RWED,,RD)`. That shows
the guess explains the message, not that it was the cause on ESXI2. Not
run: `VMSOTEL_STOP` itself with the change, against a running agent; the
VAX and I64.

Still watched: the T7 doubling warning on ESXI1. Its agent was stopped by
mistake on 11 December and restarted at once, so the doubling counts from
the new run's first CLOCK line, 142 s behind: due at about 284 s, around
4 January 2027 at about 6 s a day. The hourly repeat showed all day before
the stop (`140-142 s behind`).
