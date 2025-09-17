# gepta
Data from initial tests of Gepta-EX detector at BMM

The src/data/ directory contains sequentially numbered HDF5 files
conatining the 7-element XRF spectra measured with the Dante readout
and the vendor software.

There is also an HDF5 file with the XRF spectra measured at 19498 eV,
which is far enough above the Zr Ke edge to distinguish the elastic
and Kbeta peaks even with the poor energy resolution we were
experiencing that day.

In the src/notebooks/ directory is a Jupyter notebook used to process
the HDF5 files into an XAS spectrum.  You can also see how the ROI was
chosen for the data reduction.
