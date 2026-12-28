# <picture><source media="(prefers-color-scheme: dark)" srcset="../docs/images/pqhedge-icon.svg"><img src="../docs/images/pqhedge-icon-light.svg" alt="pqhedge" height="32" align="absmiddle"></picture> Validation record

This file retains the historical 2026-10-20/21 Linux/WSL2 `gcc 13.3` records (labelled as historical) and adds the 2026-12-28 sector-by-sector verification records against upstream base `287be78f2d1469d95aebb07e3e59fe26ed1f913c`.

No GitHub check workflows are configured on `edge-group-polito/pqhedge`; no branch protection is enabled on `main`. Every status below reflects clean-checkout reproduction and recorded command output rather than GitHub CI. **No repo-wide 100% completion claim is made while open items remain.**

---

## 2026-12-28 verification records (base `287be78f2d1469d95aebb07e3e59fe26ed1f913c`)

### Authoritative denominators

Dynamic and static denominators are tracked separately. `tools/algo_registry.json` at `287be78` declares **34 family entries** (`32` owning variants; `slhdsa-sha2` and `slhdsa-shake` are alias partitions of `slhdsa`, yielding `293` raw rows and **281 unique variants**). `results/sizes.csv` covers **274** variants (`281` minus the `7` ASCON symmetric variants, which have no `pk`/`sk`/`ct` sizes).

| Category | Denominator | Verified | Open / qualified |
|---|---:|---|---|
| Dynamic, single integrated pass (host-runnable, `KATNUM=100`, `FXP_FPR_MODE=2`) | **289 blocks / 28,900 vectors** | Recorded per sector below (`275` variants + `12` `faest-decoupled` + `2` official Falcon replays) | On-ramp T9 `gcc-14`: `231` invocations produced `231` `100`-vector `0`-failure summaries in `test-onramp-ds`; `LESS_548_345` ran against a truncated `96`-record `.rsp` in that run, was regenerated to `100` records, and timed out in a separate single-case run (90-min cap); `faest-decoupled` `12/12` PASS |
| Dynamic, second `falcon-fxp` session (`FXP_FPR_MODE=0`, `KATNUM=100`) | **2 blocks / 200 vectors** | `2/2` (`200` vectors, `0` failures) at `07949be`, reproduced in T8 | Mode `0` and mode `2` share `.rsp` paths; `291/29,100` is a two-session sum, never a single-pass count |
| Dynamic, `slhdsa-haraka-aes` (`KATNUM=100`, RISC-V only) | **6 blocks / 600 vectors** | `6/6` (`600` vectors, `0` failures) under RISC-V **functional emulation** at both `287be78` and `0089e40` | Functional emulator only (not hardware) |
| Dynamic, stateful sweeps (`CHECK_KATNUM=1`: XMSS `77`, LMS `20`, HSS `40`) | **137 parameter sets** | Strict second-member gate: **`79/137`** (**`73`** second-member generate+replay [`T8` fast sets] + **`6`** second-member replay-only [`T16`, lead-generated frozen vectors across 2 cloud images: `HSS_L3_H15_W1`/`W2` on Lightning `Linux-6.8.0-1076-aws`, `HSS_L3_H15_W4`/`W8`, `LMS_H15_W8`, and `HSS_L2_H15_W8` on Codespaces `Linux-6.8.0-1073-azure`, both `gcc 13.3.0` / glibc `2.39`, `generate.log` absent, `checkpoint_member` present, `vector_sha256` & `replay_sha256` verified, #430/#435/#459/#498/#507]). Dated replay snapshot (`2026-12-28`, #520, verified directly from disk): **`103/137`** replay-verified — **`73`** T8 fast + **`6`** T16 replay-only + **`11`** owner-replayed slow (all logs audit-inspected in #248/#263; `0/11` independently re-run) + **`10`** remaining third-env-only slow (`4` Colab b2 `Linux-6.6.159+`, `4` Lightning b1 `snapshot-l9yr7_5z`, `2` Lightning b2 `snapshot-ko_jae7a`, all `Linux-6.8.0-1076-aws` / `gcc 13.3.0` / glibc `2.39`) + **`3`** local banked-vector replays (macOS Apple Clang `15.0.0`, `HSS_L2_H20_W1`, `HSS_L2_H20_W2`, `XMSS-SHA2_20_192`, `origin_stream: "lead"`) | **`34` open** (`HSS` `12`, `XMSS` `16`, `LMS` `6`). Failed/active/reserved (no credit yet): Codespaces batch 2 (`XMSS-SHAKE_20_512`, `XMSSMT-SHA2_40/2_512`, lead-run third-env) **exited `124` (timeout)**; Codespaces batch 3 `HSS_L3_H20_W4` (`fast/shani-pthread` `341be9bf` input, pending replay at `07949beb`); private Kaggle CPU batch 1 (`4` `XMSSMT` cases, #450/#462, `0` complete); GCP VM `instance-20261228-125949` reserved for lead-run `LMS_H25_W2` (#479, ordinary coverage only); local `T16` `lms`/`hss` and `lead` `lms`/`hss`/`xmss` hit `SIGTERM` `15` (#484; `T16` `xmss` running). Dated 8-root `07949beb`-only census (`lead`, `T16`, `owner`, `Colab`, `Lightning b1+b2`, `banked`, `Kaggle`; excluding `fast/shani-pthread` `341be9bf`): **`38/64`** distinct slow sets hold a complete `1`-record `.rsp` (`HSS 14`, `XMSS 15`, `LMS 9`: `30` replay-verified + `8` awaiting replay incl. `LMS_H25_W1` generated-only), `26` lack a complete artefact |
| Static registry, native x86_64 (`STATIC_KATNUM=1`) | **281 variants** | **`275/281`** PASS on Apple Clang `15.0.0` (`a8bfda80`, `9a04df6e`); `6` Haraka-AES skipped by Makefile arch gate | `4` `MAYO` variants fail under GNU `gcc-14` (`14.1.0`) at `9a04df6e` (`228/232` on-ramp); **Tooling PR #4** open at **`a8c3881c9cf84d14bb84ea87d5bd4a5303f9caf1`** (`verify/tooling`, not a superset of gate tree `75813ec4`, #515). Owner measurement on integrated tree `53759fba6d05555ad368ab30c88ff3171493cc05` (two tools blobs byte-identical to `a8c3881c`): **direct count `232/232` on-ramp static variants PASS** under GNU `gcc-14` (each with `Test Successful (1 KAT vector(s))` in the 6-shard ledger; `275 PASS / 6 SKIP / 0 COMPILE_FAIL / 0 GEN_FAIL`, #514); independent committed-SHA evidence is `platforms`' **`9/9` PASS** reproduction (#428); standalone second-member full `232/232` `gcc-14` sweep not run |
| Static registry, RISC-V (`STATIC_KATNUM=1`, `slhdsa-haraka-aes`) | **6 variants** | **`6/6`** PASS through `tools/run_all_static_kat.sh` at `38c4eb0` under QEMU user-mode `8.2.2` (**functional emulation**) | Functional emulator only (not hardware); `readelf` confirmed RISC-V ELF for all 6 |
| Static capability gaps (unimplemented targets) | — | — | `12` `test-faest-decoupled` cases have no static code path at all (`make static-test-faest-decoupled` exits `2`; absent from `gen_static_test.py` and `run_all_static_kat.sh`); `137` stateful sweep sets have no static target |
| Archived legacy source (`legacy/*`) | **24 trees** (not coverage) | `18/24` build and self-verify standalone (`cc -O2 -std=c11 -Iinclude -I. main.c src/*.c -o test -lm`); `6/24` (`*-s-simple`) are source-only | Historical provenance only; zero Makefile targets |

**Provenance rule:** Generated `.rsp` files are intentionally not byte-identical to upstream `.rsp` files because extra per-vector randomness fields advance the AES-256-CTR DRBG after vector `0` (for Falcon-512, only vector `0` matches the official round-3 KAT for `seed`/`pk`/`sk`, and `0/100` match for `msg`/`smlen`/`sm`). Dynamic targets validate deterministic generation and replay consistency; upstream conformance is claimed only where external reference vectors are replayed directly.

### Integration trees and SHA-pinned reconstruction

Three distinct integration **Git tree hashes** (not commits; tree equality denotes content equality, not commit identity) were constructed during verification. `75813ec42f17cce6c9a3e10b3ac5c385c57ce2bc` is the tree of local-only commit `4dfdeb596e8f870fbde30b5d0fbd9c092458382b` (on no pushed ref). Because branch names moved during the run (`verify/evidence`: `caca9a21` → `ce1928e1`; `verify/tooling`: `f134f0b0` → `38c4eb05`), each tree hash is tied strictly to its six pinned commit SHAs. **Full 40-character SHAs are required on `git fetch`.**

| Tree hash | `evidence` pin | `tooling` pin | Other 4 pins (`kem` / `harness` / `onramp` / `signatures`) | Measured scope |
|---|---|---|---|---|
| `a8bfda804a30d30d062f32c98b82143af81ab3d9` | `caca9a21` | `f134f0b0` | `259949d6` / `e151bdd1` / `0089e40e` / `07949beb` | Integrated `test-all` (`25` blocks, `2,500` vectors), full static sweep (`275` PASS, `6` SKIP, `0` fail), T11 `f134f0b` selftests and Ubuntu benchmark smoke |
| `9a04df6e21f6d0b8fa46b67a2fc892859bd76425` | `caca9a21` | `38c4eb05` | `259949d6` / `e151bdd1` / `0089e40e` / `07949beb` | T11 current-content gate: both selftests PASS, real Bash `5.2.37` batch runner `275/281` PASS, `6` Haraka-AES SKIP, `0` fail (`3,702 s`) |
| `75813ec42f17cce6c9a3e10b3ac5c385c57ce2bc` | `ce1928e1` | `38c4eb05` | `259949d6` / `e151bdd1` / `0089e40e` / `07949beb` | T15 beginner guides + Haraka-AES flags; `check_links.py` `47` files / `0` broken; `test-ascon` `7/7` (`700` vectors, `7×100` `.rsp`). Prior full runs remain pinned to `a8bfda80` and `9a04df6e`, not claimed as reruns on `75813ec4` |

```sh
# Rebuild integration tree 75813ec4 (replace evidence/tooling SHAs for a8bfda80 or 9a04df6e)
git init R && cd R && git remote add f https://github.com/fraktosh/pqhedge.git
git fetch f \
  287be78f2d1469d95aebb07e3e59fe26ed1f913c \
  ce1928e1eb78ac0f07385d34a04da1eaa255311b \
  e151bdd13bd343dc16e2e5455f177ba2ccdd0247 \
  259949d63f264250de717e02276bc33455443438 \
  0089e40e7eac7ae9bd44f33542073377cce4417b \
  07949beb47ccf75b9dc03e8e002f37f074dcff6d \
  38c4eb0546ff3fdad011aa6f92e9427c0af4464e
git checkout -B recon 287be78f2d1469d95aebb07e3e59fe26ed1f913c
git merge --no-ff -m recon \
  ce1928e1eb78ac0f07385d34a04da1eaa255311b \
  e151bdd13bd343dc16e2e5455f177ba2ccdd0247 \
  259949d63f264250de717e02276bc33455443438 \
  0089e40e7eac7ae9bd44f33542073377cce4417b \
  07949beb47ccf75b9dc03e8e002f37f074dcff6d \
  38c4eb0546ff3fdad011aa6f92e9427c0af4464e
git rev-parse HEAD^{tree}   # 75813ec42f17cce6c9a3e10b3ac5c385c57ce2bc
```

### Sector verification summary (2026-12-28)

Primary macOS environment: macOS `13.7.8` (`Darwin 22.6.0`) x86_64, Apple Clang `15.0.0` (`clang-1500.1.0.2.5`) — the `make` path invokes `cc` (GNU Make's built-in `CC=cc` overrides `CC ?= gcc`) and the batch runner invokes `gcc` (`tools/run_all_static_kat.sh:237` `CC="${CC:-gcc}"`); both resolve to Apple Clang `15.0.0` on this host, and the runner banner prints the name, not the identity. GNU Make `3.81`, stock Bash `3.2.57` (isolated GNU Bash `5.2.37` for native batch-runner execution), and Homebrew GNU `gcc-14` (`14.1.0`) where explicitly noted.

| Sector / PR | Pinned SHA | Dynamic (`KATNUM=100` unless noted) | Static (`STATIC_KATNUM=1`) | Independent reproduction |
|---|---|---|---|---|
| **KEM & ASCON** (PR #2) | `259949d63f264250de717e02276bc33455443438` (docs-only delta `+2/-1`; predates F1 fix; `ML-KEM/UPSTREAM.md` dead-tag removal arrived separately via `caca9a2`) | `13/13` variants (`mlkem 3`, `hqc 3`, `ascon 7`), `1,300/1,300` vectors, `0` failures; all `13` `.rsp` counted at `100` (dynamic run before static) | `13/13` PASS (warnings: `ml-kem-*` 3 `-Wunused-result` each, `HQC2025_*` 1 qualifier-discard each, `ascon*` 0; warnings originate in `tools/gen_static_test.py`); byte-identical (`293c37a793cbfbed2d9cadb418c439df5b2cc164235589c8749f5e9ccd433a7c`, `13/13` pass) with `MAYO` patch overlaid (#426) | **T7 PASS** (`replay`, clean checkout at `259949d`); `check_links.py` `47` files, `0` broken |
| **Harness** (PR #3) | `e151bdd13bd343dc16e2e5455f177ba2ccdd0247` (`3` files, `+656/-0`, `check_determinism.sh` mode `100755`) | `test-all`: `25/25` blocks, `2,500` vectors (`23×100` generated + `2×100` official Falcon), `0` failures, `0` warnings; `69/69` parser TAP checks (normal + ASan/UBSan + concurrent) | Outside sector scope | **T10 PASS** (`replay`, clean checkout at `e151bdd`); `49` byte-identical `.rsp` files at `100` records incl. `CROSS` and `XMSS` (`XMSS-SHA2_10_256` `591,210 B`, sha256 `4e6b8c6128913087179e33e380f9fa16a05ee543b540ae1770ad6396c16a23ef`, also matched by `signatures` `make test-xmss` at `07949be`; note T5's `61` files counts `slhdsa` twice and is not additive with `49`) |
| **Signatures** (`verify/signatures`) | `07949beb47ccf75b9dc03e8e002f37f074dcff6d` (`6907deb` `FALCON-FXP` `_Alignas(16)` + `07949be` clean-tree sweep dirs) | Session A: `26/26` blocks (`2,600` vectors, `0` failures); Session B (`FXP_FPR_MODE=0`): `2/2` (`200` vectors, `0` failures); state advancement `3/3 × 9` checks PASS; sweeps (`2026-12-28`, #520): **`103/137`** replay-verified (`73` T8 + `6` T16 replay-only + `11` owner + `10` remaining third-env-only + `3` local banked-vector replays), **`34` open** (`HSS 12`, `XMSS 16`, `LMS 6`) | `24/24` PASS via POSIX-sh driver (Bash 3.2 host cannot run shipped runner); `0` fail | **T8 PASS** (`replay`, clean checkout at `07949be`): independently generated and replayed `73/137` fast sweep `.rsp` (`1` record each, `0` slow). **T16 replay-only** (`replay`, `07949be`, #430/#435/#459/#498/#507): `6/6` PASS on lead-generated frozen vectors across 2 cloud images (`HSS_L3_H15_W1`/`W2` on Lightning `Linux-6.8.0-1076-aws`; `HSS_L3_H15_W4`/`W8`, `LMS_H15_W8`, `HSS_L2_H15_W8` on Codespaces `Linux-6.8.0-1073-azure`; both `gcc 13.3.0` / glibc `2.39`, `generate.log` absent, `checkpoint_member` present, `vector_sha256` & `replay_sha256` verified). Strict second-member gate: **`79/137`** (`73` generate+replay + `6` replay-only). Owner-run only: `11` slow replays (originally `13`, minus `LMS_H15_W8` and `HSS_L2_H15_W8` promoted to T16; all logs inspected by audit in #248/#263; `0/11` independently re-run). Remaining third-env-only (`07949be`, Linux `gcc 13.3.0`): `10` slow replays (`4` Colab b2 `XMSS` height-16 + `4` Lightning b1 `snapshot-l9yr7_5z` incl. `XMSSMT-SHA2_40/2_192` and `XMSSMT-SHA2_40/2_256` + `2` Lightning b2 `snapshot-ko_jae7a` `XMSS-SHAKE256_20_256` and `XMSS-SHAKE_20_256`). Local banked-vector replays (`07949be`, macOS Apple Clang `15.0.0`): `3` slow replays (`HSS_L2_H20_W1`, `HSS_L2_H20_W2`, `XMSS-SHA2_20_192`; `origin_stream: "lead"`, `origin_path`, `passed.json`, `replay.log`, and SHA-256 verified) |
| **On-ramp & Legacy** (`verify/onramp`) | `0089e40e7eac7ae9bd44f33542073377cce4417b` (`4aab1cb` legacy docs, `2ea6af4` SDitH `aligned_alloc`, `0089e40` FAEST-R3 glibc guard) | `256/256` credited (`250` on-ramp/Haraka at `100` vectors, `0` failures, incl. `faest-r3` `4/4` in `3,857 s`, `qruov-r3` `30/30`, `faest-decoupled` `12/12`, `slhdsa-haraka` `6/6`; plus `6/6` Haraka-AES RISC-V functional emulation) | `244/244` credited (`222` baseline + `16` SDitH/FAEST-R3 re-run on `0089e40` + `6` Haraka-AES RISC-V functional emulation); `faest-decoupled` has no static code path | **T9** (`platforms`, `0089e40`): in `test-onramp-ds` (`gcc-14`, `t9_dyn_full.log`), `231` invocations printed `231` `100`-vector `0`-failure summaries (`232` `Total` lines because `LESS` prints a family total); `LESS_548_345` hit a truncated `96`-record `.rsp` (`Total : 96 vectors, 1 failures`), was regenerated to `100` records, and timed out in a separate run (`less548.log`, `Terminated: 15`, 90-min cap). `test-faest-decoupled` (`gcc-14`): **`12/12` PASS**; static Apple Clang `15`: **`232/232` PASS**, GNU `gcc-14`: **`228/232` PASS / `4 COMPILE_FAIL` (`MAYO_1/2/3/5`)**; RISC-V: **`12/12`** PASS at `0089e40` (functional emulation; static `6/6` required manual `-DSPX_HARAKA_RVAES_ACCEL`) |
| **Tooling** (`verify/tooling`, **PR #4** open at `a8c3881c`) | `f134f0b0` (F1/F5/stack/UTF-8 fixes), `38c4eb05` (Haraka-AES `FAMILY_FLAGS`, registry, README), and **`a8c3881c9cf84d14bb84ea87d5bd4a5303f9caf1`** (`MAYO` `size_t_api` fix; branch commit, not a superset of gate tree `75813ec4`, #515) | Outside sector scope | `a8bfda80`: `275/281` PASS, `6` Haraka-AES SKIP, `0` fail; `9a04df6e` (`38c4eb0`): `275/281` PASS, `6` SKIP, `0` fail (`3,702 s`, GNU Bash `5.2.37`); `38c4eb0` x86_64 `--targets slhdsa-haraka-aes`: `0 passed, 6 skipped, 0 failures`; `38c4eb0` QEMU user-mode: `6/6` PASS. `a8c3881` `MAYO` patch (`tools/gen_static_test.py` blob `30c903b51439b78fafaec5063a8217836204d292`, `tools/algo_registry.json` blob `f5cc82949b1e016b4bc8a4663c3cb9aa7cfe6210`): owner 6-shard GNU `gcc-14` (`14.1.0`) sweep on integrated tree `53759fba6d05555ad368ab30c88ff3171493cc05` returned **`275/281` PASS, `6` SKIP, `0` COMPILE_FAIL, `0` GEN_FAIL** (`879–988 s`/shard, all `6` shards exit `0`), with **direct count `232/232` on-ramp static variants PASS** (each carrying its own `Test Successful (1 KAT vector(s))` record, #514) | **T11 PASS** (`harness`, `f134f0b`+`a8bfda80` and `38c4eb0`+`9a04df6e`, **Apple Clang `15.0.0`** via `/usr/bin/gcc` confirmed by `__clang__ 1` — GNU `gcc-14` was **not** run in the T11 sweep, only on the `MAYO_1` defect probe; guest `gcc 13.3.0` ran the QEMU TCG bench smoke only); both selftests exit `0`. T11 currency across `f134f0b` → `38c4eb0` closed by source-only content identity (#436, superseding #431's binary-including count: `10,872` source files across `275` variant dirs, manifest SHA-256 `44d7f1e6f3dcec13` identical; compile-flag delta scoped strictly to arch-gated `slhdsa-haraka-aes`, excluded from x86 claim). **`a8c3881c` committed-head reproduction PASS** (`platforms` #428, clean `git archive`, GNU `gcc-14` `14.1.0`): **`9/9` PASS** (`MAYO_1/2/3/5` `size_t smlen, mlen1;` + `hawk-256` + `4` sibling-renderer controls `SLH-DSA-SHA2-128s`, `XMSS-SHA2_10_256`, `falcon-512`, `ML-DSA-44`); source-only diff vs `9a04df6e` confirmed exactly `MAYO_{1,2,3,5}/main.c:41` changed and `0` differing files in the `5` controls (#436); standalone second-member full `232/232` `gcc-14` sweep not run |
| **Evidence** (`verify/evidence`) | `ce1928e1eb78ac0f07385d34a04da1eaa255311b` (plus T12 updates) | `make BUILD="$d/build" RSPDIR="$d/rsp" test-ml-kem-512` (`100` vectors, `0` failures, `.rsp` `100`) | Covered above | `check_links.py` on merged state (`75813ec4` + `verify/evidence`, incl. `verify/kem` `259949d6` anchor fix): `47` tracked Markdown files, `0` broken links (evidence branch alone still sees pre-existing `algorithms/kem/README.md:88`, #448) |

### Independent upstream vector conformance (KEM & ASCON, PR #2)

| Family | Pinned upstream source | Scope | Observed |
|---|---|---|---|
| ML-KEM | `kyber-py` `1.2.0` (`github.com/GiacomoPope/kyber-py`), FIPS 203 | Keygen `pk`/`sk`, encaps `ct`/`ss`, decaps `ss` from explicit `d`/`z`/`m` coins (`50` per parameter set) | `150/150`, `0` mismatches |
| HQC | `gitlab.com/pqc-hqc/hqc` tag `v5.0.0`, commit `f46e54222ffb76706678a9ec8a43cd2188a12ab1`, `kats/ref/hqc-{1,3,5}` | Decapsulation only (deterministic in `sk`/`ct`, `100` records per set; upstream seed column unused) | `300/300`, `0` mismatches |
| ASCON v1.2 | `github.com/ascon/ascon-c` tag `v1.2.5`, commit `aa21b952d29ceffdd802bc03771cd7a3442a7a6f` | `3` AEAD files × `1,089` records (PT/AD lengths `0–32 B`, encrypt direction); `4` hash/XOF files × `1,025` records (msg lengths `0–1,024 B`) | `7,367/7,367`, `0` mismatches |

Total: **7,817 external records, 0 mismatches**. All three checks are structurally immune to harness DRBG divergence because none consumes a harness-generated `.rsp`. ASCON AEAD decrypt and HQC keygen/encapsulation are covered by `make test-ascon` and `make test-hqc`.

### Haraka-AES RISC-V functional emulation (not hardware)

All Haraka-AES runs below are **functional emulator results**, with no hardware timing claims.

- **Two-layer x86_64 skip gate (observed at `9a04df6e`):** Primary gate is `Makefile` (`ARCH := $(shell uname -m)` with `ifeq ($(filter riscv%,$(ARCH)),riscv64)`); on x86_64, stub targets print `SKIP: SLH-DSA-Haraka-AES requires RISC-V hardware (aes64esm). Host: x86_64` and exit `0` without writing a `.rsp`. `gen_static_test.py` then uses `requires_riscv` to emit a graceful `SKIP` instead of failing.
- **Full-system QEMU (`287be78` and re-verified `12/12` at `0089e40`):** `qemu-system-riscv64` **`8.1.3`** (`-machine virt -cpu rv64,zkne=true,zknd=true,zknh=true -m 6G -smp 4`), guest `/proc/cpuinfo` confirmed `zknd`/`zkne`/`zknh`, Ubuntu kernel `6.8.0-31-generic` `riscv64`, `ubuntu-base-24.04.3`, `gcc 13.3.0`, GNU Make `4.3`, `CC=gcc`, `CFLAGS="-O2 -std=c11 -march=rv64gc_zkne"`. Bare-metal `riscv64-unknown-elf-gcc 16.1.0` smoke test using `aes64es`/`aes64esm` printed `AOK` with `zkne=true` and trapped without it.
  - Dynamic (`KATNUM=100`): **`6/6` PASS** (`HARAKAAESp{128,192,256}f{simple,robust}`), `100` pass / `0` fail for keygen, sign, and verify each (passed at both `287be78` and `0089e40`).
  - Static (`STATIC_KATNUM=1`, manual `-DSPX_HARAKA_RVAES_ACCEL` because `287be78`/`0089e40` predate `38c4eb0`): **`6/6` PASS** (`Test Successful (1 KAT vector(s))` at both `287be78` and `0089e40`). Without `-DSPX_HARAKA_RVAES_ACCEL`, compile failed with `error: 'spx_ctx' has no member named 'rc'`.
  - Input-equivalence proof for `287be78` → `0089e40`: `git diff --name-only 287be78 0089e40 -- algorithms/legacy/SLH-DSA-Haraka-AES harness Makefile tools vectors` is empty.
- **QEMU user-mode shipped runner (`38c4eb0`):** Ubuntu `24.04` Linux `6.8.0-155`, `riscv64-linux-gnu-gcc 13.3.0`, QEMU user-mode **`8.2.2`**, `QEMU_CPU=rv64,zkne=true`, `MAKEFLAGS='ARCH=riscv64 CC=riscv64-linux-gnu-gcc'`, `CFLAGS='-O2 -std=c11 -I. -march=rv64gc_zkne -static'`. Two disjoint `tools/run_all_static_kat.sh` invocations (3 simple, 3 robust; no manual acceleration define): **`6/6` PASS**, `1` baked vector each, `0` skips/errors/failures. All six executables were confirmed as RISC-V ELF by `readelf`.
- **Independent QEMU user-mode dynamic spot-check (Lima guest):** `HARAKAAESp128fsimple`, `KATNUM=100`, `100` `.rsp` records, `0` failures (`1,814 s`).

### Cross-platform determinism and stateful slow-sweep accounting (`07949be`)

- **Cross-platform Linux/macOS determinism (`6/6` byte-identical):** All six overlapping Linux `gcc 13.3.0` / glibc `2.39` vs macOS `13.7.8` / Apple Clang `15.0.0` slow `.rsp` files matched byte-for-byte (`cmp` exit `0`, second environment rather than second member):
  - `HSS_L3_H15_W1` (Colab b1; `generate.log` is `0` bytes — binding is `vector.json.vector_sha256` plus `generated_on`): `54,929` B, `1` record, SHA-256 `4b395dfe1498dc0ed2a8448653cb5212ef674711560c296e36c42c57996a041c`
  - `HSS_L3_H15_W2` (Colab b1; `generate.log` is `0` bytes): `29,585` B, `1` record, SHA-256 `087ed7fc7a6c87f54a9d82f30b1e32245d0862fba5b9a8b9dd5c38c8d1b1ab6f`
  - Colab b2 `XMSS` height-16 sets (`4/4` matched lead's macOS `.rsp` files): `XMSS-SHAKE256_16_192` (`4,063` B, `9813eab33e740e37279f1f60fc09ff067d26a76f9a974f4c29eb5b4f8a3fa60f`), `XMSS-SHAKE256_16_256` (`6,319` B, `3800a6e5748f611c1ef3736635571623510583cb4a5f0e1bb094f4f0ee42656d`), `XMSS-SHAKE_16_256` (`6,316` B, `e8a314be76ed127c4dddc1639cd84124c1f5fdbe22973145c01a75388689c24a`), `XMSS-SHAKE_16_512` (`20,460` B, `80a6ca993825ba79569b69159b0347845dd5c8a72787fe1ca36074e78fe70db8`).
- **Independent T16 replay-only on frozen lead vectors (`07949be`, `--checkpoint-stream lead`, zero regeneration, `gcc 13.3.0` / glibc `2.39`, #430/#435/#459/#498/#507):** `6/6` PASS across two distinct cloud images (counted once in the `103/137` replay snapshot; moves strict second-member gate `73/137` → **`79/137`**, i.e., `73` generate+replay + `6` replay-only; `LMS_H15_W8` and `HSS_L2_H15_W8` moved from owner-replayed `13` → `11`):
  - Lightning (`Linux-6.8.0-1076-aws`, `cc` Ubuntu `24.04.2`): `HSS_L3_H15_W1` (`54,929` B, `4b395dfe...`) and `HSS_L3_H15_W2` (`29,585` B, `087ed7fc...`), `2m35s`, `generate.log` absent, `generated_on: null`, SHA-256 matching Colab b1 originals above.
  - GitHub Codespaces batch 1 (`Linux-6.8.0-1073-azure`, `cc` Ubuntu `24.04.1`): `HSS_L3_H15_W4` (`16,912` B, `ad963315af112e762a6c6fde7aecb0f0410777d7e886c947ac4cc97b8da0aff4`) and `HSS_L3_H15_W8` (`10,576` B, `2d89b00dc4a580a756dac2e613a2c2cb9852800ef2f7c2a8b5eb4fcd95095e60`), `10m40s`, `generate.log` absent, `generated_on: null`, SHA-256 matching Colab b2 originals and verified locally.
  - GitHub Codespaces batch 3 (`Linux-6.8.0-1073-azure`, `cc` Ubuntu `24.04.1`, `2/3` complete): `LMS_H15_W8` (`3,901` B, `vector_sha256` `170a74b1b63fdc30b929dfe94a555ba22e2cc8f1f75d084e1b47c588d055a71b`, `replay_sha256` `7fd9dcfd206396f256f785770ac5f3e7b302480701eaf7550b146f439c634437`) and `HSS_L2_H15_W8` (`7,240` B, `vector_sha256` `1fa8098f0381fa47dc7c1cfa42cc936f4672b307590b12aecb8c59645f77debd`, `replay_sha256` `27fff62259234eff8768f0d3b273949be66600183a302ce62b57a3d4ccbd10d6`), `generate.log` absent, `checkpoint_member` present, `1` `Total` block / `3` `PASS` lines each; both also matched owner macOS Apple Clang `15.0.0` bytes. Third case `HSS_L3_H20_W4` (input generated on `fast/shani-pthread` `341be9bf4a0615de9251b82484b82300ee652267`, which differs from `07949beb` only in `sha256.c` and `hss_thread_single.c` for HSS and LMS with seed-path files identical, #495/#518) is **still running** and uncredited; if accepted, any equivalence claim is scoped strictly to the HSS accelerated pair on `HSS_L3_H20_W4` alone (LMS accelerated pair untested).
- **Additional verified third-environment sets (all `1` record, `07949beb`, `Linux-6.8.0-1076-aws` / `cc` `13.3.0` / glibc `2.39`, `vector_sha256` & `replay_sha256` verified directly from disk):**
  - Lightning b1 (`snapshot-l9yr7_5z`): `HSS_L3_H20_W1` (`55,889` B, `5c314790d7d2a59834774ef193be3a7622a45dfe81830cf41c2c0f842db6a237`, `rsha` `0db6bdf8...`), `HSS_L3_H20_W2` (`30,545` B, `7dce2fd2bad3a50733165291ef2cad275cecf71e784a3424334ed071b5299dad`, `rsha` `1d4663c3...`), `XMSSMT-SHA2_40/2_192` (`7,667` B, `beab892d0676f97a3dc616270e7fa0065c32716b7b62801c19687d53d6773e92`, `rsha` `907f6569...`), and **`XMSSMT-SHA2_40/2_256`** (`12,147` B, `dadb987650b56f45956660beecd32c63c3b5a9e898cd76669c511039d99e4471`, `rsha` `96aefe26989c8a627361963e62a6f4ddda12eb49b96c8c2318273c028d1f9dcb`; promoted from generated-only to replay-verified).
  - Lightning b2 (`snapshot-ko_jae7a`): **`XMSS-SHAKE256_20_256`** (`6,575` B, `150c72856926905fa08407a5b3cf0619829281204f4b403ec1398db4e266978e`, `rsha` `7fd5d49877c5a3cd22c8aefac1fa7e75758dd0f8b194d1ad32add5d72ad94ecb`) and **`XMSS-SHAKE_20_256`** (`6,572` B, `ba6b43ada59da73eb8f1635ce87e3da20b232caee8a531884df3907201504368`, `rsha` `f57e672644741df77b6318dcd3df26c281319a21ce4c1e899b6f5091d00fb7d0`).
  - (Collection hygiene, #453: `XMSSMT` slow-sweep filenames use `_` via `sanitize()` and differ from `1`-record fast-sweep files only by layer count, e.g. `40_2` vs `40_4`, `60_3` vs `60_6`/`60_12`; match full sanitized names and assert `tier == "slow"` in `vector.json`.)
- **Receipt provenance schemas (#499, #518):** Two non-uniform receipt schemas are used: checkpoint-stream replay-only receipts (Lightning `HSS_L3_H15_W1`/`W2`, Codespaces b1/b3) record **`checkpoint_member`** (`lead/<family>/<variant>.rsp`, with `generate.log` absent and `generated_on: null`), whereas local banked-zip replay receipts below record **`origin_stream`** + **`origin_path`**. Both are positive evidence of frozen-vector consumption.
- **Local banked-vector replays (`07949be`, macOS `13.7.8` / Apple Clang `15.0.0`, outside the live sweep trees; `origin_stream: "lead"`, `origin_path`, `passed.json`, `replay.log`, and declared SHA-256 all verified):** `HSS_L2_H20_W1` (`37,449` B, `1` record, `efce82828801ded1abfb2710b7e79ed51dd407cf5db61a6e1998a14659bb16f4`, `1` passing block), `HSS_L2_H20_W2` (`20,552` B, `1` record, `fd441bf2fbd62906037cd2e44a8114716ca4ab0244bf0933efef72ef3ab8ee21`, `1` passing block), and `XMSS-SHA2_20_192` (`4,251` B, `1` record, `2a33fc4a8f8707702ae48727877c2f9ccb902e6e95bcf247e7d33924f537a950`, `1` passing block). All three are counted in the `103/137` replay-verified snapshot below.
- **Dated 8-root `07949beb`-only artefact snapshot (`2026-12-28`, #520 — `count =` records only across `lead`, `T16`, `owner`, `Colab`, `Lightning b1+b2`, `local banked`, and `Kaggle`, excluding `fast/shani-pthread` `341be9bf` inputs):** **`38/64`** distinct slow sets hold a complete `1`-record `.rsp` (`HSS 14`, `XMSS 15`, `LMS 9`): **`30`** replay-verified (`6` T16 replay-only + `11` owner + `10` remaining third-env-only + `3` local banked-vector replays) and **`8`** awaiting replay (`HSS_L2_H20_W4`, `HSS_L2_H20_W8`, `LMS_H20_W4`, `LMS_H20_W8`, `LMS_H25_W1` [`19,325` B, `1` record, generated-only after `SIGTERM` landed before `test_lms_check_slow` was built; **first measured height-25 generation time: `8.94 h`**, #485/#518], `XMSS-SHA2_20_256`, `XMSS-SHA2_20_512`, `XMSS-SHAKE256_20_192`). **`26`** lack a complete `07949beb` artefact (incl. in-flight `0`-record files; `~160–350` core-hours is the **aggregate** estimate for the deep height-25 + `XMSS^MT` class, not per-set). Separately on `fast/shani-pthread` (`341be9bf`), `HSS_L3_H20_W4` (`17,872` B, `20c69236...`) and `HSS_L3_H20_W8` (`11,536` B, `3ae070e9...`) are excluded from `07949beb` counts. Checkpoint manifest row counts (multiple producer streams) are never quoted as coverage.

### Focused samples and reproducibility checks (kept separate from default-count coverage)

- **FAEST-R3 glibc native vs fallback (`0089e40`, `KATNUM=2` sample):** Ubuntu `24.04`, GCC `13.3.0`, glibc `2.39`, isolated `BUILD`/`RSPDIR`, `make -j2 test-faest-r3 KATNUM=2`. Both `-D_GNU_SOURCE` (`HAVE_MEMPCPY` and `HAVE_EXPLICIT_BZERO` enabled) and strict C11 (compat fallbacks enabled) passed `4` variants / `8` vectors with all `4` `.rsp` files byte-identical across builds.
- **GNU `gcc-14` SDitH & FAEST-R3 spot-check (`0089e40`, `KATNUM=2` sample):** macOS x86_64, `gcc-14` (`14.1.0`), `6/6` SDitH hypercube and `4/4` FAEST-R3 passed (`2` vectors, `0` failures each).
- **Linux benchmark smoke (`f134f0b` / `a8bfda80`, settings validation only):** Ubuntu `24.04.5`, Linux `6.8.0`, GCC `13.3.0`, Python `3.12.3`, `run_bench.py --config variants_fips.json --only ml-kem-512 --cpu -1 --time 1 --min-iters 3 --max-iters 100`. `meta.json` and `raw/ML-KEM-512.json` (`keygen`, `sign`, `verify`, `iters 100`, `17` fields each, no error key) were confirmed. Guest `cpu_model` is `QEMU TCG CPU version 2.5+`; **no hardware performance claim is made.**
- **`results/sizes.csv` reproducibility (`287be78`):** `python3 -I tools/gen_size_table.py` exited `0` (`274 variants, 274 with sizes, 0 without`), matching `git show 287be78:results/sizes.csv` byte-for-byte (`md5 0ff2185fb752afa9b9fef8980de52a5d`, `12,245` bytes).

### Defects resolved and observed tooling caveats

- **F1 (static generator clobbering shared `vectors/rsp/`):** Fixed in `7b971ff` / `42c08e4` via private `TemporaryDirectory` `BUILD` and `RSPDIR`. Verified unaffected by a deliberately stale 2-record shared `.rsp` (`5` requested, `5` generated, stale file digest unchanged). Dynamic `make test-*` / `make gen-*` still share `vectors/rsp/` (a stale 2-vector `slhdsa-haraka` `.rsp` silently replayed `2` vectors with `0` failures until removed).
- **F5 (Bash 3.2 false-pass exit `0`, stack clamp, silent error exit):** Fixed in `1503049` (Bash 4+ guard exiting `1`, soft stack clamping with requested/effective banner, nonzero exit on failures, `SKIP` classification). On stock macOS Bash `3.2.57`, the runner refuses to execute with exit `1`.
- **Haraka-AES static flags:** Fixed in `38c4eb0` (`tools/algo_registry.json` `+6` lines, `tools/run_all_static_kat.sh` `[slhdsa-haraka-aes]` entry, `tools/README.md`). Architecture selection remains explicit via `MAKEFLAGS` and exported `CFLAGS`.
- **Benchmark non-UTF-8 diagnostic crash:** Fixed in `f134f0b` (`errors='backslashreplace'` in `sh()`, preserving failing exit codes).
- **Static compiler warnings (generator-owned):** `tools/gen_static_test.py` emits `-Wunused-result` for ML-KEM (`3` per variant) and discards `const` when passing `TVEC_SEED[i]` to HQC's non-const `prng_init` (`1` per variant). Pass/fail is unaffected.
- **Generator abort-on-first-failure:** `gen_static_test.py` exits on the first failing variant inside a family target (so pre-fix `make static-test-sdith` returned `rc=2` with `0` folders produced even though `6` threshold variants passed); the batch runner invokes one variant per process and is unaffected.
- **Runner folder-freshness caveat:** `tools/run_all_static_kat.sh` checks `vectors/static/<variant>/main.c` existence rather than whether the current run created it (when generation succeeds, `main.c` is overwritten, so the hazard applies when generation fails or is skipped after an earlier run); clear `build/` and `vectors/` before recorded sweeps.
- **Stateful `-check-slow` non-resumability:** `harness/gen/PQCgenKAT_sign_lms.c:158-166` iterates unconditionally from index `0` with `fopen(path, "w")` (empirically confirmed: re-running `gen_hss_check_slow` truncated `HSS_L2_H15_W1.rsp` from `1` record to `0`). In-progress variants leave `0`-record `.rsp` files, so record counts (`grep -c '^count = '`) rather than file counts must be used. Note also on macOS (`/tmp` symlinked to `/private/tmp`), single-target test builds require the realpath (`/private/tmp/.../build/test_*_check_slow`) because `ROOT` uses `abspath()`.
- **Truncated-`.rsp` signature (`LESS_548_345`):** A test summary reporting fewer vectors than `KATNUM` indicates a truncated `.rsp` rather than a cryptographic defect (during T9, `Total : 96 vectors, 1 failures` traced to a 96-record `.rsp` left by an interrupted run; after regeneration to `100` records, no failure line occurred before the 90-minute cap).
- **Warm `.PHONY` test execution:** `test-$(1)` is `.PHONY` in every family macro, so re-running `make test-<family>` skips generation when the `.rsp` is fresh but genuinely re-executes the test binaries (writing no new files — mtime checks alone miss re-executed tests).
- **Cross-branch merge ordering:** `verify/tooling` (`38c4eb0`) and `verify/onramp` (`4aab1cb`) must land with or before `verify/evidence`, because `docs/running.md` references the `MAKEFLAGS` procedure in `tools/README.md` (present only from `38c4eb0`) and `results/validation.md` notes the absent `pre-fips-migration` tag (removed from `algorithms/legacy/README.md` in `4aab1cb`). `tools/check_links.py` validates file paths and heading anchors only, not prose-section presence or cross-file agreement.

### Open items

| Item | Status | Detail |
|---|---|---|
| `34` slow stateful sweep sets (`xmss-check-slow` `16`, `lms-check-slow` `6`, `hss-check-slow` `12`) | **OPEN** | Strict second-member gate: **`79/137`** (**`73`** second-member generate+replay [`T8` fast sets] + **`6`** second-member replay-only [`T16`, lead-generated frozen vectors: `HSS_L3_H15_W1`/`W2` Lightning + `HSS_L3_H15_W4`/`W8`, `LMS_H15_W8`, `HSS_L2_H15_W8` Codespaces]). Dated replay snapshot (`2026-12-28`, #520, verified from disk): **`103/137`** replay-verified — **`73`** T8 + **`6`** T16 replay-only + **`11`** owner (logs audit-inspected in #248/#263; `0/11` independently re-run) + **`10`** remaining third-env-only (`4` Colab b2 + `4` Lightning b1 incl. `XMSSMT-SHA2_40/2_256` + `2` Lightning b2 `XMSS-SHAKE256_20_256`/`XMSS-SHAKE_20_256`, Linux `gcc 13.3.0`) + **`3`** local banked-vector replays (`HSS_L2_H20_W1`, `HSS_L2_H20_W2`, `XMSS-SHA2_20_192`). Failed/active/reserved (no credit yet): Codespaces batch 2 (`XMSS-SHAKE_20_512`, `XMSSMT-SHA2_40/2_512`, lead-run third-env) **exited `124` (timeout)**; Codespaces batch 3 `HSS_L3_H20_W4` (`fast/shani-pthread` `341be9bf` input, pending replay at `07949beb`); private Kaggle CPU batch 1 (`4` `XMSSMT` cases, #450/#462, `0` complete); GCP VM `instance-20261228-125949` reserved for lead-run `LMS_H25_W2` (#479, ordinary coverage only). `8` completed `07949beb` artefacts await replay (incl. `LMS_H25_W1` generated-only, `8.94 h` measured); `26` lack a complete `07949beb` artefact. |
| `LESS_548_345` dynamic replay (T9) | **OPEN (timeout)** | In `t9_dyn_full.log`, `LESS_548_345` ran against a truncated `96`-record `.rsp` (`Total : 96 vectors, 1 failures`, `Error 1`); after regenerating to `100` records, a separate single-case run (`less548.log`) entered the test with no failure line and exceeded a 90-minute cap (`Terminated: 15`). Earlier `FAEST_EM_128S-R3` serial timeout was superseded by its clean pass in `t9_dyn_full.log`. |
| `MAYO_{1,2,3,5}` static compile under GNU `gcc-14` | **Fixed in PR #4 at `a8c3881c` (direct `232/232` owner count)** | Two independent reproductions (`platforms` #243, `harness` #286): `_render_ds_drbg_common` (`149` variants across `11` families: `ds_drbg_cross` `18`, `ds_drbg_less` `7`, `ds_drbg_hawk` `106`, `ds_drbg_nist` `18`) hardcoded `unsigned long long smlen, mlen1;` vs MAYO's `size_t *` (Apple Clang `15` warns at lines `48`/`68`/`82` and passes; GNU `gcc-14` errors at `68`/`82`; sibling renderers at lines `559`/`671`/`786` carry the same declaration for `33` non-`size_t` variants, `6` of which are `slhdsa-haraka-aes` and uncompiled on x86_64). **Tooling PR #4** open at **`a8c3881c9cf84d14bb84ea87d5bd4a5303f9caf1`** (blobs `30c903b5...` / `f5cc8294...`; branch commit, not a superset of gate tree `75813ec4`, #515): owner measurement on integrated tree `53759fba6d05555ad368ab30c88ff3171493cc05` (two tools blobs identical to `a8c3881c`) gives a **direct count of `232/232` on-ramp static variants PASS** under GNU `gcc-14`, each with its own `Test Successful (1 KAT vector(s))` record from the 6-shard ledger (`275 PASS / 6 SKIP / 0 COMPILE_FAIL / 0 GEN_FAIL`, #514); independent confirmation on the committed SHA is `platforms`' **`9/9` PASS** reproduction (#428: `MAYO_1/2/3/5`, `hawk-256`, and `4` sibling-renderer controls). A standalone second-member full `232/232` `gcc-14` sweep has not been run (`228/232` remains the earlier `0089e40` run). |
| T9 dynamic reproduction summary | **OPEN (1 timeout)** | `231` invocations printed `231` `100`-vector `0`-failure summaries in `t9_dyn_full.log` (`LESS_548_345` open as timeout in `less548.log`, above); `faest-decoupled` `12/12` PASS; RISC-V `12/12` PASS at `0089e40` (functional emulation; static `6/6` required manual `-DSPX_HARAKA_RVAES_ACCEL`). |
| `test-faest-decoupled` static targets | **OPEN (unimplemented)** | `12` dynamic-only cases; no static code path exists (`decoupled` appears only in the Makefile's dynamic block). |
| Stateful sweep static targets | **OPEN (unimplemented)** | `137` dynamic parameter sets; only `3` defaults have static targets. |
| Haraka-AES physical RISC-V hardware | **OPEN (out of scope)** | Verified by functional emulation (`QEMU 8.1.3` / `8.2.2`), not physical silicon. |
| Host benchmark on macOS / physical Linux hardware | **OPEN (capability / scope)** | `tools/bench/` is Linux / GNU-`ld` only; Linux smoke ran under QEMU TCG (settings validation only). |
| GitHub CI / branch protection | **None configured** | Zero workflows, zero check-runs, branch protection absent on `main`. |

---

## Historical records (2026-10-20/21, Linux/WSL2 `gcc 13.3`)

Every line below is the **historical** outcome of a command run on 2026-10-20 on the benchmark host (Intel Core Ultra 7 155H, WSL2, gcc 13.3, plain `gcc`, no `-march`),
with the log kept under `bench/results_fips_20261020/logs/` (git-ignored; copy them out if you need them). "0 failures" means every
vector of every variant of the target passed (keygen, sign/encaps, verify/decaps). Anything not listed was **not run**. These entries are retained for historical context only and do not represent runs on `287be78` or later revisions.

## Pre-migration historical baseline (2026-10-20, predecessor tree not reachable in this repository)

> **Provenance note:** Earlier revisions of this file cited a `pre-fips-migration` tag. No such tag exists on `origin` or `fraktosh`, and the repository's full 81-commit history (root `b6e818d`) contains no commit with Kyber wired into the `Makefile`. The rows below are retained solely as historical notes from an unreachable predecessor tree and are not reproducible from this clone.

| Command | Result |
|---|---|
| `make distclean && make test-all` | 35 variants, 100 vectors each, 0 failures (included Kyber, Dilithium, SPHINCS+ SHA2/SHAKE/Haraka) |
| `make test-stateful-ds` | 3 of 3, 0 failures |
| `make test-ascon` | 7 of 7, 0 failures |
| `make test-onramp-ds` (then called `test-additional-ds`) | **incomplete**: stopped by the 5400 s timeout inside LESS; CROSS (18), HAWK (3) and part of LESS had passed, every later family did not run |
| static baseline | not run |

## After the FIPS imports (end of Phase 1)

| Command | Result |
|---|---|
| `make distclean && make test-all` | **23 variants**, 100 vectors each, 0 failures (ML-KEM 3, ML-DSA 3, SLH-DSA 12, Falcon 2, HQC 3) |
| `make test-fndsa-exp` | 2 of 2, 100 vectors, 0 failures |
| `make test-slhdsa-haraka` (legacy) | 6 of 6, 100 vectors, 0 failures |
| `tools/run_all_static_kat.sh` (standard families, 1 vector) | 23 of 23 pass |
| static FN-DSA | first attempt failed (the family was not registered in the batch runner — my mistake); after registering it: 2 of 2 pass |

Independent cross-checks (scripts in the session scratch area, not committed; their method and results are in each family's `UPSTREAM.md`): upstream KAT hashes for
ML-KEM and ML-DSA, NIST ACVP vectors for SLH-DSA (120 keyGen + 36 sigGen cases), the official v5.0.0 KATs for HQC (300 records), upstream's own tests for FN-DSA.

## After the restructure (Phase 2)

| Command | Result |
|---|---|
| `make distclean && make -j4 gen-all gen-fndsa-exp`, compared with a snapshot taken before the move | **25 of 25 `.rsp` files byte-identical** |
| `make KATNUM=10 gen-cross gen-less gen-hawk gen-MAYO_1-R3 gen-sqisign_p324_3-R3 gen-mqom3_cat1_gf16_fast_ct gen-xmss gen-lms gen-hss gen-slhdsa-haraka gen-ascon128v12`, same comparison | **66 of 66 `.rsp` files byte-identical** (including the 25 above) |
| `make test-all` | 23 variants, 100 vectors, 0 failures (same pass set as before the move) |
| `make test-fndsa-exp` | 2 of 2, 100 vectors, 0 failures |
| `make KATNUM=10 test-cross test-less test-hawk test-slhdsa-haraka test-stateful-ds test-ascon` | 44 test blocks, 10 vectors each, 0 failures |
| `tools/run_all_static_kat.sh` (standard families) | 23 of 23 pass |
| static FN-DSA | 2 of 2 pass |
| static sample: CROSS_1_RSDP_b, LESS_252_45, hawk-256, the 6 Haraka variants, HQC2025_1 | 10 of 10 pass (first attempt failed on my command quoting, rerun passed) |
| registry paths | all 279 `src_dir` / `include_dir` entries and all literal Makefile paths exist |

### On-ramp families after the restructure (run on 2026-10-21)

| Command | Result |
|---|---|
| `make -k -j4 KATNUM=10 test-onramp-ds` (all 232 on-ramp variants, **10 vectors each**, not the default 100) | exit 0, 232 test blocks, 0 failures |
| `make -k -j4 static-test-onramp-ds STATIC_KATNUM=1`, then each of the 232 static folders compiled with plain `gcc -O2 -std=c11 -I.` plus the registry's `static_gcc_flags` (+ `-lm`) and run (1 vector) | 228 pass, **4 fail with a segmentation fault** (`SNOVA_96_32_19_2`, `SNOVA_96_32_19_2_AES`, `SNOVA_97_33_16_2`, `SNOVA_97_33_16_2_AES`: the older SNOVA level-5 ports, default 8 MB stack) |
| the same 4 folders rerun with `ulimit -s 65536` | 4 of 4 pass (the documented stack requirement of the level-5 SNOVA ports, not a regression; `65536` KiB is supported on WSL2/Linux but exceeds macOS's `65532` KiB hard stack cap) |

Per-variant results: [`static_kat_status_onramp.csv`](static_kat_status_onramp.csv). The default-100-vector `test-onramp-ds` was not run (the pre-migration run was stopped by a 90 minute timeout), and `make test-xmss-check` / `-check-slow` and the other sweeps were not run.
This closes the gap left in the Phase 2 validation: the on-ramp families pass after the move, at 10 vectors for the dynamic tests.

## Documentation phase (Phase 3)

| Command | Result |
|---|---|
| `src/fips202/native/` (ARM / x86 FIPS 202 backends) removed from the six ML-KEM / ML-DSA trees; upstream `gen_KAT` hashes recomputed | equal to upstream `META.yml` for all six variants |
| `make test-mlkem test-mldsa` after that removal | 6 of 6, 100 vectors, 0 failures |
| `tools/run_all_static_kat.sh --targets "mlkem mldsa"` | 6 of 6 pass |
| `python3 -I tools/check_links.py` | see the end of the Phase 3 report; rerun it after editing any Markdown file |

## Follow-up changes (2026-10-21): official Falcon KAT, batch-runner stack limit, licenses

| Command | Result |
|---|---|
| Falcon round-3 package KAT files replayed through the explicit-randomness API (scratch program first, then `make test-falcon-512-official test-falcon-1024-official`) | 100/100 records for Falcon-512 and 100/100 for Falcon-1024, 0 mismatches (keygen, sign, verify) |
| the same runner on one deliberately corrupted official record (scratch copy) | 1 sign failure reported, exit 1 (the test is not vacuous) |
| `make distclean && make -j4 test-all` | exit 0, **25 test blocks** (23 variants + the 2 official Falcon replays), 100 vectors each, 0 failures |
| `make test-fndsa-exp` | exit 0 |
| `tools/run_all_static_kat.sh` (standard families, WSL2/Linux default stack limit 64 MiB) | 23 of 23 pass (note: `65536` KiB exceeds macOS's `65532` KiB hard cap; on baseline `287be78` the refusal was silent via `2>/dev/null`) |
| `tools/run_all_static_kat.sh --targets "fndsa-exp sdith-r3 sqisign-r3 snova"` (per-family compile flags applied automatically, no manual `--cflags`) | 53 of 53 pass on WSL2/Linux, including the 4 older SNOVA level-5 variants that segfaulted with the old 8 MiB stack |
| the same SNOVA level-5 variant with `--stack-kb 8192` | fails (segfault), showing that the stack limit was the cause |
| upstream license lookup (git clones and file-hash comparison, see the `UPSTREAM.md` of CROSS, LESS, HAWK, the stateful families, ASCON and `legacy/`) | licenses copied from upstream into the family folders; the closest upstream versions are recorded, not verified import points |

## Host benchmark

`bench/results_fips_20261020/` (`make bench-fips`): 25 variants, 3 operations each, 3 s budget per operation, one CPU pinned, machine about 94 % idle before and 98 % idle after; **a single run**,
so run-to-run variation is not quantified for these families (the earlier level-1 benchmark of the on-ramp schemes measured a median 26.8 % difference, maximum 82 %, between two back-to-back runs; see `bench/README.md`). The CSV is [`benchmark.csv`](benchmark.csv).
