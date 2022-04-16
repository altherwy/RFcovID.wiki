To investigate the feasibility of detecting pneumonia through RF Sensing, we employ simulations through the CST Microwave Studio. The CST Microwave Studio is a 3D electromagnetic solver purposed to simulate electromagnetic applications. In the simulations, we employ the CST Voxel Human Models library, which consists of eight human models. The description of the models are presented in the following table. 

| Name   | Age      | Gender              | Height (cm) | Weight (kg) |
|--------|----------|---------------------|-------------|-------------|
| Hugo   | N/A      | Male                | 187         | 113         |
| Baby   | 8 weeks  | Female              | 57          | 4.2         |
| Child  | 7 years  | Female              | 115         | 21.7        |
| Donna  | 40 years | Female              | 176         | 79          |
| Emma   | 26 years | Female              | 170         | 81          |
| Gustav | 38 years | Male                | 176         | 69          |
| Laura  | 43 years | Female              | 163         | 51          |
| Katja  | 43 years | Female and pregnant | 163         | 62          |



The simulation setup is basically the object (a human model in this case) is placed between antennas, and the antennas are operating at the 5 GHz band. Since we are interested mainly on the lungs, we place the antennas around the chest area of the model. We intend to scan the chest from multiple angles. However, instead of rotating the antennas or the chest, we place multiple antennas around the chest mainly to speed up the simulation time. Since lungs are placed in the chest, we choose two antennas facing the chest, and one antenna facing the back. The following figure shows an example of the setup for the **Hugo** model.

![Hugo model](https://github.com/altherwy/RFcovID/blob/main/COVID%20PIC/Hugo%20Full.png)

As mentioned earlier, we employ the Voxel human models in the simulations. For each model, we investigate two scenarios, healthy and pneumonia-infected lungs. The objective is to determine if there is a difference between the existence/absence of pneumonia in terms of signal’s attenuation (A), phase shift (φ), and time delay, and whether or not the difference is significant. We simulate pneumonia by adding fluid inside the lungs as illustrated in the following figure.

![Hugo infected lungs](https://github.com/altherwy/RFcovID/blob/main/COVID%20PIC/Hugo%20Infected.png)