# Battery Health Diagnostics (Python)

![SOH vs cycle](soh_vs_cycle.png)

Python analysis of NASA Li-ion battery aging data: state of health (SOH), end of life,
impedance growth, dQ/dV and a simple end-of-life prediction.

## Objective

Turn raw battery test data into the KPIs a battery test lab uses: how fast each cell ages,
when it reaches end of life (80 % SOH), how internal resistance changes, and what the
discharge curve shows about ageing.

## Data

NASA Ames Prognostics Center of Excellence – Li-ion Battery Aging Dataset (CSV version on Kaggle).
Eight cells with clean data: B0005, B0006, B0007, B0018 (24 °C) and B0029–B0032 (43 °C).
See `data_README.md` for how to download the files.

## What the notebook does

1. **Load and clean** – read `metadata.csv`, keep the 8 cells, convert Capacity, Re and Rct to numbers.
2. **SOH** – number the discharge cycles per cell; SOH = capacity ÷ highest measured capacity × 100.
3. **End of life** – first cycle where SOH drops below 80 %.
4. **Impedance** – Re and Rct per EIS test, average per cell.
5. **Rct vs capacity loss** – correlation across the 8 cells.
6. **EOL prediction** – linear regression on the first 60 cycles, compared with the actual EOL.
7. **dQ/dV** – discharge curve and differential capacity of B0032, cycle 1 vs cycle 40.

## Key results

- B0006 aged fastest: final SOH 58 %, end of life at cycle 61.
- Four of the eight cells dropped below 80 % SOH, between cycle 61 (B0006) and cycle 124 (B0007).
  The 43 °C cells were tested for only 40 cycles.
- Cells with higher average Rct showed more capacity loss (correlation 0.71, 8 cells – an association, not proof of cause).
- The linear EOL model was close for B0006 (5 cycles off) and B0018 (11), but far off for B0007 (46) and B0005 (75),
  because ageing is not linear.
- For B0032, the dQ/dV peak around 3.3 V became smaller between cycle 1 and cycle 40, a sign of capacity loss.

![Impedance](impedance_re_rct.png)
![Rct vs capacity loss](rct_vs_capacity_loss.png)
![dQ/dV](dqdv_b0032.png)

## Limitations

- SOH uses the highest measured capacity of each cell as reference, because the first cycle of the 43 °C cells was unusually low.
- Capacity loss = (max − min) / max × 100 (highest to lowest measured capacity).
- Only eight cells; the EOL model is a simple linear baseline.

## Tools

Python (pandas, NumPy, matplotlib, scikit-learn), Google Colab

## How to run

1. Download the data as described in `data_README.md`
2. `pip install -r requirements.txt`
3. Open `Battery_Health_Diagnostics.ipynb` and run all cells
