# Backup Ring Calculator

Simple static web app to calculate O-ring backup ring sizes (`Backup ID × OD × Thickness`) using the Max Spare housing table and standard B/U sizing instructions.

## Inputs
- **O-ring ID (mm)**
- **O-ring Cross Section (C/S) (mm)** — looks up groove depth `t` and suggests the standard backup thickness
- **Backup Thickness (mm)** — auto-filled when available and editable anytime

## Calculation
1. `t_used = t - 0.1`
2. `PCD = ID + C/S`
3. `B/U OD = PCD + t_used`
4. `B/U ID = B/U OD - (2 × t_used)`
5. `B/U Thickness = auto-suggested or user-entered value`
