# Verification Test Plan: Q-Channel Protocol Tracker

| | |
|---|---|
| **Project** | AMBA Q-Channel Protocol Tracker and Checker |
| **Language / tool** | SystemVerilog, Xilinx Vivado 2024.1 (xsim) |
| **Items under verification** | `q_channel_tracker.sv`, `q_channel_assertions.sv`, `q_channel_coverage.sv` |
| **Stimulus source** | `tb/tb_top.sv` (behavioral controller FSM + device FSM) |

---

## 1. Purpose and scope

This plan describes how the three checking modules of this project are verified:

- the **tracker** (logs signal changes and state transitions to a table),
- the **SVA checker** (four protocol assertions, A1–A4),
- the **functional coverage** module (covergroup `cg_q_channel`).

There is no real power-controller or device RTL in this project. The testbench plays both roles with two
small state machines, so the "design under test" here is the checking logic itself. The plan therefore
answers three questions:

1. Does the tracker log every signal change and state transition correctly, and flag illegal ones?
2. Do the assertions stay silent on legal traffic and fire on illegal traffic?
3. Does the stimulus exercise every state, transition, and scenario the protocol allows?

**Out of scope:** synthesis, a real controller/device DUT, UVM, formal verification, timing analysis.

---

## 2. Verification environment

| Component | File | Role |
|---|---|---|
| Package | `rtl/q_channel_pkg.sv` | State enum, `decode()`, `is_legal()`, `state_name()` |
| Tracker | `rtl/q_channel_tracker.sv` | Passive monitor, writes `q_channel_tracker.log` |
| Assertions | `rtl/q_channel_assertions.sv` | A1–A4 concurrent assertions, `fail_count` output |
| Coverage | `rtl/q_channel_coverage.sv` | Covergroup sampled on every clock |
| Testbench | `tb/tb_top.sv` | Clock/reset, controller FSM, device FSM, summary print |

**Run-time controls (plusargs):**

| Plusarg | Default | Effect |
|---|---|---|
| `+NUM_TXNS=<n>` | 20 | Number of request/response rounds |
| `+ACCEPT_PCT=<n>` | 70 | Percentage of requests the device accepts (rest are denied) |
| `+INJECT_BUG` | off | Device accepts and denies in the same cycle on the 3rd transaction |

In Vivado these are passed through `xsim.simulate.xsim.more_options`, e.g.
`-testplusarg NUM_TXNS=150 -testplusarg INJECT_BUG`.

---

## 3. Features to verify

### 3.1 Tracker

| ID | Feature |
|---|---|
| T-01 | Logs a row whenever `QREQn`, `QACCEPTn`, `QDENY`, or `QACTIVE` changes between clock edges |
| T-02 | Labels each signal with the correct direction (`QREQn` is Controller → Device; the other three are Device → Controller) |
| T-03 | Logs a `STATE` row (`FROM -> TO`) on every protocol state change, and only on a change |
| T-04 | Marks a legal transition `OK` and an illegal one `*** ILLEGAL TRANSITION ***` |
| T-05 | Logs nothing while `rst_n` is low |
| T-06 | Timestamp is the clock edge at which the new value was first sampled (one clock after the waveform change) |

### 3.2 Assertions

| ID | Rule |
|---|---|
| A1 | `QACCEPTn` low and `QDENY` high never occur in the same cycle |
| A2 | After `QREQn` falls, it stays low until the device responds |
| A3 | After `QREQn` rises, it stays high until the device is back in `Q_RUN` |
| A4 | The device only starts a response while a request is pending |

### 3.3 Coverage

| ID | Coverpoint / cross | Bins |
|---|---|---|
| C-01 | `cp_qreqn`, `cp_qacceptn`, `cp_qdeny`, `cp_qactive` | rise and fall for each signal |
| C-02 | `cp_state` | 6 legal states, plus `illegal_bins` for `Q_ILLEGAL` |
| C-03 | `cp_transition` | the 7 legal arrows of the state diagram |
| C-04 | `cp_outcome` | accepted (`Q_STOPPED`), denied (`Q_DENIED`) |
| C-05 | `cp_active_level` | `QACTIVE` idle / busy |
| C-06 | `cx_outcome_x_active` | outcome × `QACTIVE` level |

---

## 4. Test cases

| ID | Test | Configuration | Expected result | Covers | Status |
|---|---|---|---|---|---|
| TC-01 | Reset behavior | any run | No tracker rows before reset release; first row appears after it | T-05 | Executed (every run) |
| TC-02 | Accept path | random traffic | Sequence `Q_RUN → Q_REQUEST → Q_STOPPED → Q_EXIT → Q_RUN`, all rows `OK` | T-01, T-03, T-04, C-03 | Executed (Run 1) |
| TC-03 | Deny path | random traffic | Sequence `Q_RUN → Q_REQUEST → Q_DENIED → Q_CONTINUE → Q_RUN`, all rows `OK` | T-01, T-03, T-04, C-03 | Executed (Run 1) |
| TC-04 | Randomized mixed traffic | `NUM_TXNS=150`, `ACCEPT_PCT=70` | 0 SVA failures, `Result: PASS`, accepted + denied = 150, 0 `ILLEGAL` rows in log | A1–A4, T-01–T-04 | Executed (Run 1) |
| TC-05 | QACTIVE toggling | random, same run as TC-04 | `QACTIVE` rises and falls; logged with Device → Controller direction | T-02, C-01, C-05 | Executed (Run 1) |
| TC-06 | Negative: simultaneous accept and deny | `INJECT_BUG`, `NUM_TXNS=150` | A1 fires, `Result: FAIL`, tracker logs the illegal state, illegal covergroup bin is hit | A1, T-04, C-02 | Executed (Run 2) |
| TC-07 | Accept-only traffic | `ACCEPT_PCT=100` | Only the accept path is taken; 0 denies; 0 SVA failures | A1–A4, C-04 | Planned |
| TC-08 | Deny-only traffic | `ACCEPT_PCT=0` | Only the deny path is taken; 0 accepts; 0 SVA failures | A1–A4, C-04 | Planned |
| TC-09 | Longer regression | `NUM_TXNS=500` or more, varied accept percentages | 0 SVA failures, 0 illegal rows, coverage still 100% | A1–A4 | Planned |
| TC-10 | Negative: request withdrawn before response | new bug-injection mode needed | A2 fires | A2 | Planned |
| TC-11 | Negative: request re-asserted low during exit | new bug-injection mode needed | A3 fires | A3 | Planned |
| TC-12 | Negative: device responds with no request pending | new bug-injection mode needed | A4 fires | A4 | Planned |

---

## 5. Assertion plan

| Assertion | Quiet on legal traffic | Fires on illegal traffic |
|---|---|---|
| A1 | Verified (TC-04) | Verified (TC-06) |
| A2 | Verified (TC-04) | Not yet tested (TC-10) |
| A3 | Verified (TC-04) | Not yet tested (TC-11) |
| A4 | Verified (TC-04) | Not yet tested (TC-12) |

A1 is the only assertion with a negative test so far. A2–A4 are shown to stay quiet on legal traffic, but
this plan does not yet prove they would fire on a violation. TC-10 to TC-12 close that gap.

---

## 6. Coverage plan

- **Goal:** 100% functional coverage from `cg.get_inst_coverage()`, printed as
  `[COVERAGE] Q-Channel functional coverage = ...` at the end of the run.
- **Clean-run expectation:** every legal bin in C-01 to C-06 is hit, and the `illegal` bin in `cp_state`
  is hit **zero** times.
- **Bug-run expectation:** the `illegal` bin is hit once per cycle the illegal state persists. Vivado
  reports each hit as an `ERROR` line in the Tcl Console. The overall coverage number is unaffected.
- **Report:** a per-coverpoint, per-bin HTML report is generated for each run with
  `write_xsim_coverage` and `export_xsim_coverage`, and stored under `docs/`.

---

## 7. Pass and fail criteria

**A clean run passes when all of these hold:**

1. Console shows `SVA failures : 0` and `Result : PASS`.
2. `Requests accepted + Requests denied = NUM_TXNS`.
3. The tracker log contains no `ILLEGAL TRANSITION` row.
4. Functional coverage is 100%.
5. The simulation reaches `$finish` (it does not stop early or crash).

**A bug-injection run passes when all of these hold** (the console `Result` is expected to read `FAIL`):

1. A1 fires at least once.
2. The tracker log contains `ILLEGAL TRANSITION` rows for entering and leaving `Q_ILLEGAL`.
3. The illegal covergroup bin is hit.
4. `Requests accepted + Requests denied = NUM_TXNS − 1` (the injected transaction is not counted).
5. The simulation still reaches `$finish`.

---

## 8. Execution

1. Add the five source files to the Vivado **simulation sources** fileset, set `tb_top` as top.
2. Set `xsim.simulate.runtime` to `-all`.
3. Set `xsim.simulate.xsim.more_options` to
   `-cov_db_name q_channel_cov -cov_db_dir cov` plus the plusargs for the test being run.
4. Run Behavioral Simulation and read the summary block in the Tcl Console.
5. Read `q_channel_tracker.log` from `<project>.sim/sim_1/behav/xsim/`.
6. In the Tcl Console, generate the coverage report:
   `write_xsim_coverage -cov_db_dir cov -cov_db_name q_channel_cov`, then
   `export_xsim_coverage -cov_db_name q_channel_cov -cov_db_dir cov -output_dir cov_report -open_html true`.

---

## 9. Results traceability

| Run | Test | Configuration | Outcome |
|---|---|---|---|
| Run 1 | TC-01 to TC-05 | `NUM_TXNS=150` | 104 accepted, 46 denied, 0 SVA failures, `PASS`, 100% coverage, finished at 23475 ns. Log has 600 `STATE` rows, 0 illegal. |
| Run 2 | TC-06 | `INJECT_BUG`, `NUM_TXNS=150` | 104 accepted, 45 denied, 4 SVA failures (A1), `FAIL` as expected, 100% coverage, finished at 23485 ns. Log has 2 `ILLEGAL TRANSITION` rows. |

**Why 4 assertion failures but 2 log rows in Run 2:** the forced condition (`QACCEPTn` low and `QDENY`
high) lasts 4 clock cycles. A1 and the covergroup's illegal bin fire once per cycle (4 times). The tracker
logs only on a state *change*, so it records two rows: entering `Q_ILLEGAL` and leaving it.

Evidence files are in `docs/`: console output, tracker logs, waveform screenshots, and the coverage
reports for both runs.

---

## 10. Known limitations and future work

- The "device" is a random responder. It does not deny because `QACTIVE` is high, so the
  `QACTIVE` signal is covered but not functionally tied to the accept/deny decision.
- Stimulus is randomized with `$urandom_range` and plusargs. There are no `rand` classes or constraints.
- Tracker log accuracy is checked by reading the log against the waveform. There is no automated
  log-versus-waveform comparison.
- Negative testing covers A1 only (see Section 5). TC-10 to TC-12 are planned.
- The tracker samples on the clock edge, so a signal change shorter than one clock period would not be
  logged. This matches how a synchronous design would see the signals.
- Only one simulator (Vivado xsim) has been used.
