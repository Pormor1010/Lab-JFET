# Validation (Lab 05)

## Test environment
- Python: 3.14.2 (`py -3`)
- Command run from project root: `C:\Users\B6827496\Documents\Default Project\Lab-JFET`
- Units convention: `IDSS, ID (mA)`, `VP, VGS, VDD, VDS (V)`, `RD, RS (kOhm)`

## Manual reference calculations

### Transfer case (J3)
Given: `IDSS = 8 mA`, `VP = -4 V`, `VGS = -2 V` (valid range `VP <= VGS <= 0`)

Shockley equation:
`ID = IDSS * (1 - VGS/VP)^2`

Substitute:
`ID = 8 * (1 - (-2)/(-4))^2`
`ID = 8 * (1 - 0.5)^2`
`ID = 8 * (0.5)^2`
`ID = 8 * 0.25 = 2 mA`

Expected: `ID = 2 mA`

### Self-bias case (J4)
Given: `VDD=15 V, RD=2 kOhm, RS=1 kOhm, IDSS=8 mA, VP=-4 V`, `VG≈0` (gate via RG to ground)

Equations:
- `VGS = VG - VS = -ID*RS = -ID*1 = -ID` (V, because mA*kOhm = V)
- `ID = IDSS*(1 - VGS/VP)^2 = 8*(1 - (-ID)/(-4))^2 = 8*(1 - ID/4)^2`

Solve:
`ID = 8*(1 - ID/2 + ID^2/16) = 8 - 4*ID + ID^2/2`
`ID^2/2 - 5*ID + 8 = 0`
`ID^2 - 10*ID + 16 = 0`
`(ID - 2)(ID - 8) = 0`

Roots: `ID = 2 mA` or `ID = 8 mA`

Physical root selection:
- `ID=2 mA -> VGS = -2 V` (inside `VP <= VGS <= 0`, valid)
- `ID=8 mA -> VGS = -8 V` (outside range, less than `VP = -4 V`, not physical for Shockley active region)

Therefore choose `IDQ = 2 mA`, `VGSQ = -2 V`.

Then:
- `VD = VDD - ID*RD = 15 - 2*2 = 11 V`
- `VS = ID*RS = 2*1 = 2 V`
- `VDS = VD - VS = 9 V` (or `VDD - ID*(RD+RS)=15-2*3=9 V`)

Saturation check (N-channel): `VDS >= VGS - VP`?
`9 >= (-2 - (-4)) => 9 >= 2` -> PASS (saturation model applicable)

## Test cases (actual runs)

| Case | Input / Condition | Expected | Observed (from program) | PASS/FAIL |
|---|---|---|---|---|
| J1 | `IDSS=8 mA, VP=-4 V, VGS=0 V` | `ID = IDSS = 8 mA` | `VGS=0 V -> ID=8 mA`, region `shockley_active` (from `transfer` command) | PASS |
| J3 | `IDSS=8 mA, VP=-4 V, VGS=-2 V` | `ID = 2 mA` by Shockley manual calc | `VGS=-2 V -> ID=2 mA`, region `shockley_active` (from `transfer` command) | PASS |
| J4 | `VDD=15 V, RD=2 kOhm, RS=1 kOhm, IDSS=8 mA, VP=-4 V` | Physical Q-point: `IDQ=2 mA, VGSQ=-2 V, VDS=9 V`, satisfies `VGS=-ID*RS` and `VDS>=VGS-VP` | `IDQ=2 mA, VGSQ=-2 V, VS=2 V, VD=11 V, VDS=9 V`; checks `VP<=VGS<=0 = True`, `VDS>=VGS-VP = True` (limit 2 V); status `valid_saturation_q_point` | PASS |
| J5 | Same as J4 but `VDD=6 V` | `IDQ,VGSQ` same from bias equation (`2 mA, -2 V`) but `VDS = 6-2*3 = 0 V`, so `VDS >= VGS-VP` fails (`0 >= 2`) => Warning/model not applicable | `IDQ=2 mA, VGSQ=-2 V, VS=2 V, VD=2 V, VDS=0 V`; `VDS>=VGS-VP = False` (limit 2 V); status `warning_model_not_applicable` with warning message | PASS |

## Additional checked cases (optional)

| Case | Input / Condition | Expected | Observed | PASS/FAIL |
|---|---|---|---|---|
| J2 | `IDSS=8 mA, VP=-4 V, VGS=-4 V` | Cutoff boundary `ID = 0 mA` | `VGS=-4 V -> ID=0 mA`, region `cutoff` | PASS |
| J6a | `VP = +4 V` (invalid for this lab convention) | Reject invalid parameter | `ERROR: Invalid VP=4.0 V ... VP must be negative` | PASS |
| J6b | `VGS = +1 V` (outside lab scope) | Reject/out-of-scope, no Shockley result | `valid=False`, message `outside lab scope (VGS > 0)` | PASS |

## Commands used
```powershell
py -3 src/main.py transfer --idss 8 --vp -4
py -3 src/main.py self-bias --vdd 15 --rd 2 --rs 1 --idss 8 --vp -4
py -3 src/main.py self-bias --vdd 6 --rd 2 --rs 1 --idss 8 --vp -4
py -3 src/main.py plot --idss 8 --vp -4 --out outputs/transfer_curve.png
```

## Notes / conclusion
- Transfer model matches Shockley hand calculation (J3) and boundary cases (J1, J2).
- Self-bias solver selects the physical root (`IDQ=2 mA`, not `8 mA`) by limiting search to `VP <= VGS <= 0`.
- When supply is too low (J5), program does **not** report a fake valid Q-point; it reports warning because saturation condition fails.
