# Results Reproduction for ShapeShifter
This directory contains Jupyter notebooks to reproduce figures in the paper. There are four notebooks:
- ``approximation_test.ipynb`` reproduces Figures 12(a) and 12(b).
- ``block_duplication_test.ipynb`` reproduces Figures 15(a), 15(b) and 15(c).
- ``reconfiguration_tets.ipynb`` reproduces Figures 10(a), 10(b), 11, 18(a), 18(b), 19(a), and 19(b). 
- ``scalability_test.ipynb`` reproduces Figures 13(a) and 13(b).

## Reconfiguration Test
If a real Tofino 2 switch is available, we provide a Python script to reconfigure models on the switch and measure the reconfiguration time. The script is located at ``conext26-paper15-artifacts/test/reconfiguration_test.py``. This script retrieves the IP address of the Tofino 2 switch from [``network.yaml``](../hardware/network.yaml). To execute the script:
```
python test/reconfiguration_test.py --system SS          # SRAM. Results saved to test/reconfiguration/ss_s_ds1.csv
python test/reconfiguration_test.py --system SS_RANGE    # TCAM. Results saved to test/reconfiguration/ss_t_ds1.csv
python test/reconfiguration_test.py --system SS --reconfiguration-model differential        # Differential reconfiguration, SRAM. Results saved to test/reconfiguration/ss_s_d_ds1.csv
python test/reconfiguration_test.py --system SS_RANGE --reconfiguration-model differential        # Differential reconfiguration, TCAM. Results saved to test/reconfiguration/ss_t_d_ds1.csv
```