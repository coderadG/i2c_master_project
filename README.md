# I2C Master Controller (Verilog)

RTL design and simulation-based verification of an I2C master controller in Verilog, built as a team project for the NXP Women in Tech program. The master performs single-byte writes and reads to a 7-bit slave address at 100 kHz (Standard mode) from a 50 MHz system clock, and reports `busy`, `done`, and `ack_error` to the host.

![Verilog](https://img.shields.io/badge/HDL-Verilog-0A7BBB)
![Simulation](https://img.shields.io/badge/sim-Icarus%20Verilog-4B5563)
![Clock](https://img.shields.io/badge/SCL-100%20kHz-1f6feb)

This repository is a fork of the team repository [rachana-hegde-1/i2c_master_project](https://github.com/rachana-hegde-1/i2c_master_project), synced with its final `main`.

## Overview

An I2C master has to turn one host request ("write byte `0xAA` to slave `0x50`") into a precise sequence of events on two open-drain wires: a START condition, the address and R/W bit sent MSB first, an ACK sampled from the slave, the data byte, a second ACK, and a STOP condition. The design splits that job into three layers:

- **Timing (P2):** divides the 50 MHz clock into the four phases of each 100 kHz SCL period.
- **Bit level (P3):** executes one bus command at a time (START, STOP, write a bit, read a bit, send ACK/NACK) by driving or releasing SCL and SDA across those phases.
- **Byte level (P4):** sequences a whole transaction as a series of bit commands, checks each ACK, captures read data, and drives the host handshake.

A behavioural slave model and testbenches check the result in simulation.

## Specifications

| Parameter | Value |
|---|---|
| System clock | 50 MHz (20 ns period) |
| SCL frequency | 100 kHz, Standard mode |
| Timing | 4 phases per SCL period, 125 system clocks (2.5 us) per phase |
| Addressing | 7-bit |
| Transfer size | Single byte per transaction |
| R/W encoding | `0` = write, `1` = read |
| Reset | Active-high, synchronous (see Known issues for P3) |
| Bus | Open-drain: drive low for `0`, release for `1`, sampled through 2-flop synchronizers |

Out of scope for this baseline: 10-bit addressing, repeated START, multi-byte transfers, multi-master arbitration, runtime-programmable SCL frequency, and FPGA implementation. The full interface is specified in [`docs/interface_contract.md`](docs/interface_contract.md).

## Architecture

```mermaid
flowchart LR
    Host["Host<br/>start, slave_addr, rw, write_data"] --> P4
    P2["i2c_scl_gen (P2)<br/>timing tick + phase"] -- tick --> P3
    P4["i2c_byte_ctrl (P4)<br/>transaction sequencer"] -- "bit_cmd, bit_din, bit_vld" --> P3["i2c_bit_ctrl (P3)<br/>bit-level bus driver"]
    P3 -- "bit_done, bit_dout, ready" --> P4
    P3 -- "scl_oe, sda_oe" --> Bus["SCL / SDA<br/>open-drain + pull-ups"]
    Bus --> Slave["i2c_slave_model<br/>behavioural slave"]
    P4 --> Status["read_data, busy, done, ack_error"]
```

There is no separate top-level `i2c_master` module in the repository yet; the testbenches wire P3 and P4 together directly (see Known issues).

### Transaction sequences

```text
Write: START -> {addr, 0} -> slave ACK -> data byte -> slave ACK -> STOP -> done
Read:  START -> {addr, 1} -> slave ACK -> data byte in -> master NACK -> STOP -> done
NACK:  ack_error = 1, STOP is still sent, done pulses
```

### Modules

**`rtl/i2c_scl_gen.v` (P2).** A counter emits a one-clock `timing_tick` every 125 system clocks and advances a 2-bit `phase`. Parameters `CLK_FREQ_HZ` and `I2C_FREQ_HZ` set the rate; `enable` gates the generator.

**`rtl/i2c_bit_ctrl.v` (P3).** Accepts a bit command when `ready`, then steps through four phases on each tick, driving `scl_oe` and `sda_oe`. It samples SDA during the high part of SCL on reads, raises `bit_al` if it releases SDA to send a `1` but sees SDA low (arbitration loss), waits if SCL stays low after being released, and pulses `bit_done` when the command finishes. `bus_busy` is set by START and cleared by STOP.

**`rtl/i2c_byte_ctrl.v` (P4).** A nine-state FSM (`IDLE`, `START`, `ADDR`, `AACK`, `WDATA`, `DACK`, `RDATA`, `MNACK`, `STOP`). For each state it waits until P3 is ready, issues one bit command, and advances on `bit_done`. Address and write data are shifted out MSB first from `tx_sr`; read bits are shifted into `rx_sr`. On an address NACK it skips the data phase and goes straight to STOP; on a data NACK it finishes the byte, sets `ack_error`, then STOPs. A read ends with the master sending NACK, as the I2C spec requires for the last byte. If P3 reports arbitration loss, the transaction aborts without further bus activity and raises both `arb_lost` and `ack_error`, so a failed transfer can never look successful. `start` is accepted only while `busy` is low, `done` is a one-clock pulse, and `ack_error` clears when the next transaction is accepted.

**`tb/i2c_slave_model.v` (P6).** A behavioural slave at address `0x50` that detects START/STOP, shifts in the address and write data, drives read data, and can be forced to NACK through `set_nack()` for negative tests.

## Verification

| Testbench | What it checks | Result (Icarus Verilog 12.0) |
|---|---|---|
| `tb/tb_i2c_byte_ctrl.v` | P4 alone against a stand-in for P3: reset values, two writes, address NACK, data NACK, `ack_error` clearing, two reads, `read_data` held across a write, `start` ignored while busy, P3 not ready, arbitration-loss abort and recovery, reset mid-transaction. Also checks the exact bit-command sequence of each transaction. | All tests passed |
| `tb/tb_p4_p3_integration.v` | Real P4 + real P3 on an open-drain bus with the P6 slave: writes, reads, wrong-address NACK | Prints `INTEGRATION PASSED`, with 7 known issues in other blocks: read data does not match (P6 slave read timing) and the bus is not released when idle (P3 drives both lines low by default) |
| `tb/i2c_scl_gen_tb.v` | P2 tick and phase timing | Runs; ticks every 2.5 us |
| `tb/i2c_master_tb.v` | Planned top-level test: driver tasks, passive START/STOP monitor, scoreboard, 4 directed tests | Does not compile: it instantiates `i2c_master`, which is not in the repository |
| `tb/i2c_tb.v` | Alternative top-level testbench | Does not compile, for the same reason |

## Known issues

- **No top-level module.** The interface contract defines `i2c_master` with the host ports plus `scl`/`sda`, but no file implements it, so `make sim` fails with `i2c_master referenced ... missing`.
- **Reset polarity mismatch.** P3 uses an active-low asynchronous reset (`rst_n`), while the contract, P2 and P4 use an active-high synchronous `reset`.
- **P3 idle drive.** When idle, P3 drives SCL and SDA low instead of releasing them, so the bus is not free between transactions.
- **Read path.** In the P3+P4 integration test the byte read back does not match the slave's data; the test marks this as a known issue in the P6 slave's read timing.
- **Operator precedence in P3.** After a command finishes, `current_cmd <= I2C_BCMD_NOP` sits outside the `if (current_cmd == STOP)` because that `if` has no `begin`/`end`. The effect is harmless here, since the command is cleared after every command anyway.

## Project structure

```text
.
|-- Makefile                      make sim / make wave / make clean (needs the top-level module)
|-- docs/interface_contract.md    Team interface, timing, and transaction contract
|-- include/i2c_defs.vh           Bit-command encodings shared by P3 and P4
|-- rtl/
|   |-- i2c_scl_gen.v             P2: timing tick and phase generator
|   |-- i2c_bit_ctrl.v            P3: bit-level command controller
|   `-- i2c_byte_ctrl.v           P4: byte-level transaction sequencer
|-- tb/
|   |-- i2c_master_tb.v           P6: top-level testbench with driver, monitor, scoreboard
|   |-- i2c_slave_model.v         P6: behavioural I2C slave
|   |-- i2c_scl_gen_tb.v          P2 unit testbench
|   |-- tb_i2c_byte_ctrl.v        P4 unit testbench
|   |-- tb_p4_p3_integration.v    P4 + P3 integration testbench
|   `-- i2c_tb.v                  Alternative top-level testbench
|-- sim/                          Simulation outputs (ignored by git)
`-- waves/                        VCD waveform dumps (ignored by git)
```

## Getting started

Requires [Icarus Verilog](https://steveicarus.github.io/iverilog/) (`iverilog`, `vvp`) and, for waveforms, GTKWave.

```bash
git clone https://github.com/coderadG/i2c_master_project.git
cd i2c_master_project
mkdir -p sim waves
```

P4 unit test (run from `tb/`, because the testbench writes its waveform to `../waves/`):

```bash
iverilog -g2005 -Iinclude -o sim/p4 rtl/i2c_byte_ctrl.v tb/tb_i2c_byte_ctrl.v
cd tb && vvp -n ../sim/p4
```

Expected last line: `ALL TESTS PASSED`.

P4 + P3 integration test:

```bash
iverilog -g2005 -Iinclude -o sim/p4_p3 rtl/i2c_byte_ctrl.v rtl/i2c_bit_ctrl.v \
    tb/i2c_slave_model.v tb/tb_p4_p3_integration.v
vvp -n sim/p4_p3
gtkwave waves/tb_p4_p3_integration.vcd
```

Add `+strict` to `vvp` to make the known issues count as failures.

SCL generator test:

```bash
iverilog -o sim/scl rtl/i2c_scl_gen.v tb/i2c_scl_gen_tb.v && vvp -n sim/scl
```

## Team and contributions

The team divided the work into seven parts: P1 architecture and interface contract, P2 clock and timing, P3 bit-level controller, P4 byte-level controller, P5 register-file host interface, P6 verification infrastructure, and P7 testbench. P5 was dropped when the contract fixed a direct-signal host interface (`start`, `slave_addr`, `rw`, `write_data`, `read_data`, `busy`, `done`, `ack_error`) instead of a register map.

| Member | GitHub | Work |
|---|---|---|
| Srilekha Reddy | | P1: architecture and the interface contract |
| Sai Nidhi | | P2: SCL generator and its testbench |
| Sanjana Shanbhag | | P3: bit command controller; P7: testbench; final simulation run and report |
| Rachana Hegde | [rachana-hegde-1](https://github.com/rachana-hegde-1) | P6: verification infrastructure (slave model, top-level testbench); repository setup, merges, and integration of P4 with P3 |
| Radhika Goel | [coderadG](https://github.com/coderadG) | Synopsis; P5 register-file interface (later dropped from scope); P4: byte command controller |

### My contributions (Radhika Goel)

My work on this project went through three stages. Some of it is no longer on `main`, but it shaped the final design.

**1. Planning and synopsis.** Early on, I proposed the first breakdown of the project into parts so the team could divide the work. I wrote the project synopsis, the proposal the team submitted before starting, and made edits to it after teammates reviewed it.

**2. P5, the register-file host interface.** I was first assigned P5: a register-mapped host interface with control, status, transmit and receive registers. The frozen interface contract later replaced that register map with direct signals (`start`, `slave_addr`, `rw`, `write_data`, `read_data`, `busy`, `done`, `ack_error`), so P5 was dropped from the baseline. My first P4 design and its integration testbench were built around that P5 interface.

**3. P4, the byte command controller.** When P5 was dropped, I took over P4 and wrote the first versions of three files:

- `rtl/i2c_byte_ctrl.v`: a seven-state FSM that accepted host command pulses (`cmd_start`, `cmd_write`, `cmd_read`, `cmd_stop`, which could be combined), issued one bit command to P3 at a time and waited for `bit_done`, shifted bytes out and in MSB first, sampled the slave's ACK, drove ACK or NACK after a read, supported repeated START, and aborted to idle on arbitration loss.
- `tb/tb_i2c_byte_ctrl.v`: a self-checking unit testbench with a stand-in for P3 and nine tests, including write with ACK and NACK, repeated START, reads ending in ACK or NACK, STOP-only, and arbitration loss followed by recovery.
- `tb/tb_p4_p5_integration.v`: an integration testbench driving P4 from a register-file model.

My first version still talked to P4 through the old P5 register-file interface. When Rachana pointed out that P5 no longer existed, I removed my P4 files from `main` so they could be replaced, and Rachana revised P4 for the new interface and pushed the updated version. The version on `main` keeps my core design (the issue-one-bit-command-and-wait-for-`bit_done` loop, the `launch`/`finish` tasks, MSB-first shift registers, ACK sampling through a read command, and the arbitration-loss abort) and changes it to the final contract: the host handshake became `start`, `slave_addr`, `rw`, `write_data`, `busy`, `done`, and `ack_error`; reset became active-high and synchronous; P4 now waits for P3's `ready`; each transaction always ends with STOP; and repeated START was dropped because it is outside the baseline. The unit testbench was rewritten for the new interface and extended to check the exact bit-command sequence, and the P4+P3 integration testbench replaced the P4+P5 one.

## Tech stack

Verilog (IEEE 1364), Icarus Verilog, GTKWave, Git.
