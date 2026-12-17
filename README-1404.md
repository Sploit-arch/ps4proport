# FW 14.04 - one-button HEN / GOLDHEN

Press **HEN** or **GOLDHEN** on the console. That is the whole operating
procedure. HEN loads `patches/hen_1404_v2.bin`, GOLDHEN loads
`bin/goldhen_b19.bin`; the kernel chain and loader steps are the same, only
the payload profile differs.

    python serve_1404.py

then on the PS4 browser open `http://<this-pc>:1992/index.html`, wait for the
buttons to arm (**HEN** / **GOLDHEN**), and press the one you want.

The same page also runs from **static hosting** (GitHub Pages,
`https://sploit-arch.github.io/ps4proport/`): there is no server, so the page
itself sends the seven commands into the live primitive and gates the answers.
See "Static hosting" below.

On a PS4 Pro, step 1 pauses on a `window.confirm` dialog ("GOLDHEN — MANUAL
DMEM TEST, PS4 PRO 14.04") and releases 12 ownerless DMEM blocks in the
q=0x41 window after you accept. Cancel releases nothing and the run stops at
the gate.

`--port N` runs it beside `serve_zrm.py` instead of fighting it for 1992.

## What the button actually does

Nothing new. It is the session of **2026-12-05** turned into a button: the
same seven commands, in the same order, with the same gates, and the gate text
is checked against **the console's own answer** rather than assumed from the
absence of an error.

| # | step | sent | gate the answer must contain |
|---|------|------|------------------------------|
| 1 | kernel chain + .text patches | `stages/01_fire_bh.js` | `"JLE":true` and `"bad":0,"sy_call":true` |
| 2 | safe-exit gate | a one-line read of `window.__SR_SAFE` | `"verdict":"SAFE-TO-DIE"` |
| 3 | `HEN loader` / `GOLDHEN loader` | `stages/02_hen_def.js` | `H4 ready` |
| 4 | payload allowlist | `H4.load('hen')` / `H4.load('goldhen')` | `"passed":true` |
| 5 | map RWX + copy | `H4.mapit()` | `"spotBad":0` |
| 6 | byte read-back | `H4.check()` | `"ready":true` |
| 7 | launch | `H4.go('LAUNCH')` | `"started":true` |

**A failed gate stops the run.** Verified by injection, not by reading the
code: forcing step 2 to answer wrong leaves the transcript at

    step 2 (safe-exit gate): the console's answer does not contain '"safe":true'
    -- stopping before the next step

and steps 3-7 are never sent, so the loader is never even defined. The happy
path was verified the same way: all 7 gates present, `JB-DONE`, and a second
press refused with `already done`.

The static in-page runner was exercised the same way against a fake console
over a plain `http.server` (so every `/jbstat` really 404s): the happy path
arms, sends the seven commands in order and ends `DONE` / `GOLDHEN launched`;
with step 2 poisoned it stops at

    step 2 (safe-exit gate): the console's answer lacks "verdict":"SAFE-TO-DIE" -- {"safe":true,"verdict":"NOT-SAFE"}

and only steps 1-2 ever reach the console's eval hook.

## Why it is wired through the server and not into the bootstrap

`chain_afunix.js` here is the 14.04 bootstrap that ran the chain on hardware:
it long-polls `GET /cmd`, evals what it gets with the exploit primitive in
scope, and POSTs the answer to `/result` - and `/cmd` already refuses to hand
out a second command while one is in flight. So a run is just "push a stage,
wait for its result, check its gate, push the next", which the server does in
`jb_thread()`.

The 14.02 package did this differently: its `chain_afunix.js` carries a
`window.__RUN` hook that fetches `/auto1400.js`. **That hook does not exist in
the 14.04 bootstrap**, and the standing rule here is *never reimplement the
bootstrap*. Driving it from the server needs no edit to it at all.

The button arms only once `GET /jbstat` reports `page_alive` - i.e. once the
console's own REPL is long-polling `/cmd`. Arming on anything else would queue
work that nothing is listening for.

## Static hosting (GitHub Pages)

A static host has no `/cmd`, no `/result`, no `/jbstat` - everything 404s. The
page therefore carries an in-page runner: the same seven commands, same order,
same gates, sent straight into the live primitive.

For that, `chain_afunix.js` gained one hook, placed exactly at the REPL entry
(after `mark("REPL", "UP. SAFE: ...")`, where the `/cmd` loop used to be the
only continuation):

- `window.__gr1404Eval(code)` - the same `eval` the `/cmd` loop does, inside
  the same closure, so `p`, `callAddr`, `libkernelBase`, `off`, `alloc`,
  `int64` are in scope for the eval'd stage.
- `window.__gr1404ReplUp = true` - the REPL is up (the static twin of
  `page_alive`; the buttons arm on it).
- One startup probe tells the hosts apart: `GET /jbstat` answering JSON means
  `serve_1404.py` is there (server mode, `/cmd` long-poll, identical to
  before); a 404 means static hosting, and the module parks on a never-settling
  promise so it never unwinds the primitive.

The page polls `/jbstat` once per second. A JSON answer means server mode and
the old `/jb` + `/jbstat` flow runs unchanged. A non-JSON 404 switches to
static mode: the buttons arm when `__gr1404ReplUp` is true, and a press runs
`runStatic()` - it fetches `stages/01_fire_bh.js` (wrapped with the same
compact-summary IIFE the server uses), evals it via `__gr1404Eval`, checks the
gate text against the returned value (unwrapping JSON string layers exactly
like the server's `jb_cands`), then sends steps 2-7 as literals:
`{safe:...,verdict:...}`, `stages/02_hen_def.js`, `H4.load('<kind>')`,
`H4.mapit()`, `H4.check()`, `H4.go('LAUNCH')`. A failed gate stops the run
before the next step is sent.

## Step 1, the part that was hard

The post-HEN panic `failed to free DMEM: 2` is fixed by **two bytes** in
kernel `.text`, carried as the 25th entry of the kexec patch table:

    rva 0x427df0   (VA 0xffffffff82627df0)
      stock : 0f 8e 2d 01 00 00    jle  82627F23
      patch : 90 e9 2d 01 00 00    nop ; jmp 82627F23

The displacement is untouched: a `jcc rel32` is 6 bytes and a `jmp rel32` is
5, so a `90` in front leaves the jump ending at the same address the `jcc` did
and it resolves to the same target. Taking it unconditionally skips **only**
the blockpool destructor's DMEM release walk - `82627F23` onward is still the
complete teardown (`mtx_lock`, `LIST_REMOVE` with both sanity checks,
`dec dword_FFFFFFFF844CD270[idx]`, `mtx_unlock`, `free(pool)`). Cost: DMEM
blocks leak until reboot.

If that patch ever fails to verify, step 1 falls back to pinning `f_count` at
`struct file + 0x28` on each open pool, which needs no page-table walk because
`struct file` is a UMA object. Offsets are measured from `finit` (`822C5680`)
and `blockpool_create` (`82628050`), not assumed.

## Contents

| file | bytes | sha256 (first 16) | origin |
|------|-------|-------------------|--------|
| `index.html` / `h.html` | 12764 | `7951a22e70b45f5a` | new; ES5 only, HEN + GOLDHEN buttons, static in-page runner |
| `chain_afunix.js` | 1241227 | `8d558aa3f3cb406d` | the zrm 14.04 chain + in-page eval hook at the REPL |
| `int64.js` | 2787 | `a79a3334a3f2c75b` | verbatim |
| `mem.js` | 28202 | `4a1b688e8061372b` | verbatim |
| `rpc_worker.js` | 6534 | `b3b0e3ee54284764` | verbatim |
| `stages/01_fire_bh.js` | 269258 | `8b31c2e15ec6e38b` | the b33 GoldHEN Pro fire, `PRO_DMEM_MANUAL` lane, English dialog |
| `stages/01_fire_bh_bn_map_lane.js` | 265624 | `6bf97a7f91074038` | the previous step-1 stage, unreferenced |
| `stages/02_hen_def.js` | 14673 | `2e17a2accc1cb5fd` | the H4 loader, dual profile (`hen` + `goldhen`) |
| `patches/hen_1404_v2.bin` | 574464 | `15bcd0bb546e2164` | the HEN 2.2.0 blob (`H4.load('hen')`) |
| `bin/goldhen_b19.bin` | 324984 | `7d5985ae6ffd22d6` | the GoldHEN blob (`H4.load('goldhen')`) |
| `serve_1404.py` | 40606 | `d101fa207757607c` | `serve_zrm.py` + `/jb?payload=` + `/jbstat` |

Re-measured on 2026-12-17 against the files on disk: the step-1 stage is the
b33 GoldHEN Pro fire (with the `PRO_DMEM_MANUAL` lane, confirm dialog in
English), the page carries the HEN and GOLDHEN buttons and the Pro query
params, the server passes the pressed payload to `H4.load('hen')` or
`H4.load('goldhen')`, and it wraps step 1 so the console answers with a
compact gate summary (`"JLE":true`, `"bad":0,"sy_call":true`) instead of the
whole RA tree. `chain_afunix.js` is the zrm bootstrap with one addition - the
`__gr1404Eval` / `__gr1404ReplUp` hook at the REPL entry (see "Static
hosting"). Hash the files before a run; this table is a snapshot, not a
live check.

The HEN blob's full sha256 is
`15bcd0bb546e2164e2640bcded2fa8835d4f769b5043288c9636bc7ec37210fe`, the
GoldHEN blob's is
`7d5985ae6ffd22d66f2a25dd56d0ce3212f87fdd4e67bd7d309401bba2991870`, and
`H4.load()` refuses to proceed unless its own structural gates pass on the
chosen blob (16 gates for `hen`, 10 for `goldhen`).

## Operating notes, learned the hard way

- **One press per boot.** A second run in the same boot cannot work: the cred
  gate sees a cred it does not recognise and takes the no-write branch, and
  the kexec stage sees the kernel already patched. Cold boot between attempts.
- **Do not Refresh and do not go Back.** Reloading a page that is driving the
  exploit kills it.
- HEN restarts SceShellUI itself, so the screen blinks and this page closes.
  That is step 7 succeeding, not a crash.
- Nothing on the console is deleted: `/data/hen`, `hen.ini`, plugins and
  settings are left as they are.
- The run leaks DMEM blocks and some VA until reboot. Harmless in a HEN
  session.

## What is NOT claimed here

The buttons have been exercised against a **fake console** in both hosting
modes - server mode (`serve_1404.py`, both payload paths, the happy path and a
forced gate failure) and the static in-page runner (plain `http.server`, all
`/jbstat` 404s) - but not yet against the PS4. The seven commands they send
are exactly the ones that succeeded on hardware; the *buttons* have not driven
a real run yet. The first real press is the test.
