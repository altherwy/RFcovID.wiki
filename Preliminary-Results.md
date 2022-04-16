Since we employ three antennas in the [simulations](https://github.com/altherwy/RFcovID/wiki/Simulation-Setup), we measure the attenuation (A) and the wrapped phase shift (ϕ) at the three antennas. Specifically, we measure the {S11, S21, S12, S22, S13, S31, S32, S23, S33} parameters. In the results, we plotted the signal’s attenuation (A) and phase shift (ϕ) for healthy lungs against pneumonia-infected lungs. The signal we used in the simulation is a Gaussian signal.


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

The following figure shows the difference in A and ϕ between the healthy and pneumonia-infected lungs of Katja model. 
![Katja Attenuation and Phase shift](https://github.com/altherwy/RFcovID/blob/main/Result%20Figures/Katja_s_params.png)

Similar to Hugo model, Katja model exhibits a significant signal attenuation between healthy and pneumonia-infected lungs in the transmitted signals at 5.117 GHz. Also, the phase is shifted by 1 radian (≈ 57◦) but at a different frequency than the attenuation. Contrary to Hugo model, Katja model exhibits insignificant differences to both A and ϕ in the reflected signals.

***

# Gustav Model
The following figure shows the **Gustav** model.
![Gustav model](https://github.com/altherwy/RFcovID/blob/main/Models%20Figures/Gustav%20Full.png)

The following figure shows the difference in A and ϕ between the healthy and pneumonia-infected lungs of Gustav model. 
![Gustav Attenuation and Phase shift](https://github.com/altherwy/RFcovID/blob/main/Result%20Figures/Gustav_s_params.png)

Gustav model follows in the footsteps of Katja model; a measurable signal attenuation and phase shift in the transmitted signals and a negligible effect on the other s-parameters measurements.

***

# Donna Model
The following figure shows the **Donna** model.
![Donna model](https://github.com/altherwy/RFcovID/blob/main/Models%20Figures/Donna%20Full.png)

The following figure shows the difference in A and ϕ between the healthy and pneumonia-infected lungs of Donna model. 
![Donna Attenuation and Phase shift](https://github.com/altherwy/RFcovID/blob/main/Result%20Figures/Donna_s_params.png)

Donna model follows in the footsteps of Katja model; a measurable signal attenuation and phase shift in the transmitted signals and a negligible effect on the other s-parameters measurements.

***


# Laura Model
The following figure shows the **Laura** model.
![Laura model](https://github.com/altherwy/RFcovID/blob/main/Models%20Figures/Laura%20Full.png)

The following figure shows the difference in A and ϕ between the healthy and pneumonia-infected lungs of Laura model. 
![Laura Attenuation and Phase shift](https://github.com/altherwy/RFcovID/blob/main/Result%20Figures/Laura_s_params.png)

Laura model follows in the footsteps of Katja model; a measurable signal attenuation and phase shift in the transmitted signals and a negligible effect on the other s-parameters measurements.

***


# Emma Model
The following figure shows the **Emma** model.
![Emma model](https://github.com/altherwy/RFcovID/blob/main/Models%20Figures/Emma%20Full.png)

The following figure shows the difference in A and ϕ between the healthy and pneumonia-infected lungs of Emma model. 
![Emma Attenuation and Phase shift](https://github.com/altherwy/RFcovID/blob/main/Result%20Figures/Emma_s_params.png)

Of the adult human models, Emma shows the minimum attenuation and phase shift between healthy and pneumonia-infected lungs.
***


# Child and Baby Models
The following figure shows the **Child** model.
![Child model](https://github.com/altherwy/RFcovID/blob/main/Models%20Figures/Child%20Full.png)

The following figure shows the **Baby** model.
![Baby model](https://github.com/altherwy/RFcovID/blob/main/Models%20Figures/Baby%20Full.png)

The following figure shows the difference in A and ϕ between the healthy and pneumonia-infected lungs of Child model. 
![Child Attenuation and Phase shift](https://github.com/altherwy/RFcovID/blob/main/Result%20Figures/Child_s_params.png)

The following figure shows the difference in A and ϕ between the healthy and pneumonia-infected lungs of Baby model. 
![Baby Attenuation and Phase shift](https://github.com/altherwy/RFcovID/blob/main/Result%20Figures/Baby_s_params.png)

Of all human models, however, Child and Baby models show the minimum signal attenuation and phase shift according to the figures above. The common theme between those two models is weight, height, and age. According to the table from the [Simulation Setup](https://github.com/altherwy/RFcovID/wiki/Simulation-Setup) page, they are the thinnest, shortest, and youngest of all models. Weight, Height, and Age are three of the factors affecting the size of the lungs. We believe that as the lungs become small physically, their effect on A and ϕ becomes small, as evident by the results of those two models.

