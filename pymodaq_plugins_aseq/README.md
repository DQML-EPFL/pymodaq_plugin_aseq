# pymodaq_plugins_aseq

DAQ_1DViewer plugin `Aseq_lr1` for the ASEQ LR1 spectrometer.

* Parameters: `n_avg` (spectra averaged per grab), `time_exposure` (ms), `dll_path`.
* Output: averaged raw spectrum (counts) vs wavelength (nm, from the calibration in the device flash).
* With and without dark subtraction.

**adcDLL1.dll is 32-bit**, so PyMoDAQ must run in a 32-bit Python environment (e.g. `aseq32`). 

You will find in hardware\client  and hardware\wrapper two lines to complete with four local file path for the dll file and environment.

Install: `pip install -e .` in this folder, then pick `Aseq_lr1` in the 1D detectors list.
