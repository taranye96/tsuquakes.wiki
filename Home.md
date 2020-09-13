Welcome to the tsuquakes wiki!

# Code Workflow and Overview
The main steps are:
## 1. Generate Synthetic Data
Generate suites of synthetic rupture scenarios and waveforms using code from this repository https://github.com/dmelgarm/MudPy.git (commonly referred to as FakeQuakes).  The basic script that runs all of this code is **mentawai.fq.py** but it can be varied to have different values for rupture parameters.  More detailed instructions on how to fill out the script are found on the next wiki page: FakeQuakes Script.  
## 2. Compute IMs and Spectra 
Compute the following IMs: PGD, PGA, PGV, tPGD and tPGA.  Bin the Fourier spectra and obtain avg values for the bins. The script used to do all of this is **synthetic_calc_mpi.py**.  This is the parallelized version of the script; however, there is an unparallelized version called **synthetic_calc.py**.  IMs and spectra for the observed data are also needed for Step 3.  The script **mentawai.py** computes these. 
## 3. Calculate and Plot Residuals
Calculate and plot the residuals between the observed and synthetic data.  The script used to do this is **residuals.py**    