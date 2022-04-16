Since we employ three antennas in the simulations, we measure the attenuation (A) and the wrapped phase shift (ϕ) at the three antennas. Specifically, we measure the {S11, S21, S12, S22, S13, S31, S32, S23, S33} parameters. In the results, we plotted the signal’s attenuation (A) and phase shift (ϕ) for healthy lungs against pneumonia-infected lungs. The signal we used in the simulation is a Gaussian signal.


# Hugo Model
The following figure shows the **Hugo** model.
![Hugo model](https://github.com/altherwy/RFcovID/blob/main/Models%20Figures/Hugo%20Full.png)

The following figure shows the difference in A and ϕ between the healthy and pneumonia-infected lungs of Hugo model. 
![Hugo Attenuation and Phase shift](https://github.com/altherwy/RFcovID/blob/main/Result%20Figures/Hugo_s_params.png)

In the figure, we notice a measurable difference between healthy and pneumonia-infected lungs in both the reflected signals (i.e. S12 and S21) and the transmitted signals (i.e. S13 and S31). In the latter, the difference is as high as ≈ 27 dB at frequencies 5.92 (S13) and 5.93 GHz (S31). Regarding ϕ, we notice a phase shift of ≈ π at 5.93 GHz for both S13 and S31. However, such a phase shift is infinitesimal for the reflected signals despite the 1 dB difference in attenuation at ≈ 5.36 GHz. This indicates that A and ϕ can be different depending on the frequency and whether or not the signal is reflected (e.g., S12) or transmitted (e.g., S13). Another remark from the figure is related to the other transmitted signals (i.e., S23 and S32); from the figure, S23 and S32 do not exhibit a behaviour similar to S13 and S31. We believe this is because antenna 2 is not facing the infected part of the lungs as opposed to antenna 1. Finally, there is insignificant signal attenuation between healthy and pneumonia-infected lungs for the same antenna measurements (i.e., S11, S22, and S33) at all tested frequencies in the 5 GHz band.

***
# Katja Model
The following figure shows the **Katja** model.
![Katja model](https://github.com/altherwy/RFcovID/blob/main/Models%20Figures/Katja%20Full.png)
