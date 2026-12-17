# Data provenance

These CSV files are numeric exports of the supplied workbooks, not newly measured data. The original row order and numeric values are retained; missing cells remain blank. The first two files use columns A–C (time, manipulated variable, process variable). The raw collection uses A–F; F has no source header and is deliberately left unidentified. Channel mappings in the raw collection are not independently verified.

The cached fit parameters in the two curve-fitting workbooks differ from the final presentation:

| Source | K | Time constant (s) | Delay (s) |
|---|---:|---:|---:|
| Project2_CurveFitting | 1.85333 | 71.97495 | 18.37492 |
| Lab 11 workbook | 1.63667 | 133.44609 | 20.99404 |
| Revised presentation | 1.663 | 70.85 | 18.11 |

Do not treat these exports as the verified source of the presentation's final model. The original MATLAB/Simulink and LabVIEW project files were not supplied.
