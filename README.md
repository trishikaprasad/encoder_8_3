# 8-to-3 Binary Encoder using Verilog HDL

## 📌 Project Overview

This project implements an **8-to-3 Binary Encoder** using Verilog HDL.

An 8-to-3 encoder is a combinational logic circuit that converts 8 input lines into a 3-bit binary output. When one input line is HIGH, the encoder generates the corresponding 3-bit binary code at its output.

The design is implemented using Behavioral Modelling and verified through testbench simulation using **Xilinx Vivado 2025.2**.

## 🎯 Project Objectives

- Design an 8-to-3 Binary Encoder using Verilog HDL.
- Understand the working principle of binary encoders.
- Implement combinational logic using Verilog.
- Understand the use of `always @(*)` and `case` statements.
- Write a testbench for functional verification.
- Analyze simulation waveforms using Vivado.

## ⚙️ Features

- 8 input lines.
- 3-bit binary output.
- Combinational logic design.
- Behavioral Modelling.
- Implemented using `always @(*)` and `case`.
- Testbench-based functional verification.

## 🔌 Input and Output Description

| Signal | Direction | Width | Description |
|---|---|---|---|
| `A` | Input | 8-bit | Encoder input lines |
| `Y` | Output | 3-bit | Encoded binary output |

## 📊 Truth Table

| Active Input | Binary Output |
|---|---|
| A[0] = 1 | 000 |
| A[1] = 1 | 001 |
| A[2] = 1 | 010 |
| A[3] = 1 | 011 |
| A[4] = 1 | 100 |
| A[5] = 1 | 101 |
| A[6] = 1 | 110 |
| A[7] = 1 | 111 |

**Note:** This is a simple one-hot encoder. It assumes only one input is HIGH at a time. If multiple inputs are HIGH, the output is not guaranteed to represent a valid priority result. The default case produces `000` for invalid input combinations.

## 🧠 Working Principle

The encoder takes 8 input signals and produces a 3-bit binary output.

Each input corresponds to a unique binary code.

For example:

- When `A[0] = 1`, output is `000`.
- When `A[3] = 1`, output is `011`.
- When `A[5] = 1`, output is `101`.
- When `A[7] = 1`, output is `111`.

Since the circuit is combinational, the output changes according to the input without requiring a clock signal.

## 💻 RTL Design

The design is implemented using Behavioral Modelling with:

- `always @(*)` for combinational logic.
- `case` statements for input pattern selection.
- `default` condition for handling other input combinations.

RTL source file:

`rtl/encoder_8to3.v`

## 🧪 Testbench and Verification

A Verilog testbench is used to verify the encoder functionality.

The testbench checks:

- All 8 one-hot input combinations.
- Corresponding 3-bit binary outputs.
- Correct combinational behavior.
- Output response to input changes.

Testbench file:

`testbench/tb_encoder_8to3.v`

## 📈 Simulation Results

The design was simulated using **Xilinx Vivado 2025.2**.

The simulation waveform verifies that all 8 one-hot input combinations produce their corresponding 3-bit binary outputs.

### Simulation Waveform

![8-to-3 Encoder Simulation Waveform](https://github.com/trishikaprasad/encoder_8_3/blob/main/Screenshot%202026-12-22%20132615.png?raw=true)

[View Simulation Waveform](https://github.com/trishikaprasad/encoder_8_3/blob/main/Screenshot%202026-12-22%20132615.png)

## 🛠️ Tools and Technologies Used

- **HDL:** Verilog HDL
- **Design Methodology:** Behavioral Modelling
- **Simulation Tool:** Xilinx Vivado 2025.2
- **Verification:** Verilog Testbench
- **Concepts:** Digital Electronics, Combinational Logic, Binary Encoder

## 📁 Repository Structure

```text
8-to-3-binary-encoder/
│
├── rtl/
│   └── encoder_8to3.v
│
├── testbench/
│   └── tb_encoder_8to3.v
│
├── simulation/
│   └── waveform.png
│
└── README.md
```

## 📚 Key Learning Outcomes

Through this project, I strengthened my understanding of:

- Combinational circuit design.
- Binary encoder operation.
- Truth tables and binary conversion.
- Behavioral Modelling in Verilog.
- `always @(*)` and `case` statements.
- Testbench development.
- Simulation and waveform analysis.

## 🚀 Future Improvements

- Implement an 8-to-3 Priority Encoder.
- Add a Valid Output signal.
- Explore Gate-Level Modelling.
- Implement and test the design on an FPGA.

## 👨‍💻 Author

**B.Tech Electronics and Communication Engineering Student**

Areas of Interest:
- VLSI Design
- RTL Design
- Verilog HDL
- Digital Electronics
- ASIC Design
- FPGA Design

---

⭐ If you find this project useful, feel free to star the repository!
