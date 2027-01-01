# AXI3 burst verification study

`AXI3` · `SYSTEMVERILOG` · `UVM`

AXI slave model and UVM burst sequences for fixed, incrementing and wrapping transfers.

## How it works

The slave exposes four-bit burst lengths and four byte strobes. The testbench has reset, legal burst and error sequences. Its monitor tracks data in an array using internal DUT address signals. The public DUT is a slave. Multi-master arbitration is outside this example.

**UVM driver → AXI slave → Bus monitor**

[Start with the source](dut.sv) · [Related implementation](tb.sv)

## Reproduction notes

Compile dut.sv then tb.sv with UVM enabled and select tb. Only errwrrdfix is started in the reviewed test. The legal sequence starts are commented out.

## Verification matrix

| Requirement | Method | Status |
|---|---|---|
| Read data | Monitor array using DUT addresses | Implemented |
| Boundary behavior | Start a four-beat word WRAP at 0x1C. Expect 1C, 10, 14, 18 hex. Stall RREADY mid-burst and check payload stability. Repeat with partial byte enables. | Proposed regression |
| Coverage closure | Collect per-seed results and cross coverage | Unconfirmed |

## Review note

The monitor indexes expected data with DUT nextaddr and rdnextaddr. A common address error can escape. Derive addresses from accepted start, size, length and burst independently.

---

[Gagandeep L S](https://github.com/Gagandeep-25) · [Project files](https://github.com/Gagandeep-25/axi3-multi-master)
