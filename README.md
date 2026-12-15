# UART Protocol Analyser — Verilog RTL on Vicharak Shrike Lite FPGA

> **Repository Type:** Architecture & Technical Showcase *(RTL & bitstream sources kept private)*

A hardware **UART 8N1 receiver & protocol analyser** written in **Verilog HDL** and deployed onto the **Vicharak Shrike Lite** board (**Renesas SLG47910 ForgeFPGA** + **RP2040**), featuring a deterministic **4-state FSM** and **115200 baud** mid-bit sampling generator.

---

## RTL & Deployment Flow

```mermaid
flowchart LR
    RX["Asynchronous UART RX\n(115200 Baud 8N1)"] --> BAUD["Baud Rate Tick Generator\n(Mid-Bit Sampling Strobe)"]
    BAUD --> FSM["4-State Verilog FSM\nIDLE → START → DATA → STOP"]
    FSM --> DEC["8-Bit Shift Register\n& Verified ASCII Output"]
    GCSH["Go Configure Software Hub\n(GCSH Synthesis)"] --> RP["RP2040 Bridge\n(Thonny Bitstream Loader)"]
    RP --> FPGA["Renesas SLG47910\nForgeFPGA Fabric"]
```

---

## Key Engineering Highlights

- **4-State Synchronous FSM:** Clean deterministic state transitions (`IDLE`, `START`, `DATA[0..7]`, `STOP`) preventing metastability and framing glitches.
- **115200 Baud Mid-Bit Sampling:** Precision clock divider samples each incoming serial bit at the center of its bit period.
- **Simulation & Hardware Verification:**
  - Verified state transitions and decoded ASCII bytes across all states using **Icarus Verilog** self-checking testbenches and **GTKWave** timing waveforms.
  - Synthesized targeting **Renesas SLG47910** in **Go Configure Software Hub (GCSH)** and uploaded bitstream via **Thonny IDE (MicroPython)** onto the **RP2040 → FPGA** bridge.

---

*© Shlok Shah — Closed-source engineering showcase.*
