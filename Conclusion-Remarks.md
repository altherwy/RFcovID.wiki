From the discussion and the figures in [Preliminary Results](https://github.com/altherwy/RFcovID/wiki/Preliminary-Results) page, we noticed that placing an antenna directly facing the infection is important to detect the infection. This observation is highlighted by the measurable difference between healthy and infected lungs in S13 and S31 measurements across different figures. The location of antenna 1 in those measurements is directly facing the infection. In contrast, the transmitted signals for antenna 2 (S23 and S32), which does not face the infection directly, are almost identical for both the healthy and pneumonia-infected lungs except for Hugo model. Since in real-life experiments we cannot know the location of infections beforehand, our approach to scan from multiple angles is not only justified but encouraged. The reason why Hugo model shows a measurable difference for antenna 2 as opposed to the other models is because Hugo model has fewer Tissues than the other seven models. Thus, signals travelling through Hugo model will behave differently than signals travelling through the other models.

The following table shows for each human model the largest attenuation between healthy and infected lungs at which frequency. 

| Model Name | Maximum Attenuation (dB) | S-Parameter | Frequency (GHz) |
|------------|--------------------------|-------------|-----------------|
| Hugo       | 27.125023                | S13         | 5.922           |
| Katja      | 26.518644                | S31         | 5.117           |
| Gustav     | 10.533399                | S31         | 5.195           |
| Donna      | 4.610951                 | S31         | 5.638           |
| Laura      | 2.533100                 | S13         | 5.927           |
| Child      | 0.598080                 | S13         | 5.211           |
| Emma       | 0.588457                 | S13         | 5.188           |
| Baby       | 0.190997                 | S13         | 5.393           |

The table shows the human models in order based on the attenuation from the highest to the lowest. From the table, we notice how human models respond differently to different frequencies. For instance, Katja model shows the maximum attenuation between healthy and pneumonia-infected lungs at 5.1117 GHz, whereas Donna shows the maximum attenuation at 5.638 GHz. Also, the order in the table follows no obvious explanation. One possible explanation is to correlate the size of the lungs to the signal attenuation as we did with the Child and Baby models earlier. Factors such as age, gender, weight, height, ethnicity, physical activity, altitude and others, affect the size of the lungs. From the information available to us though the CST Voxel Human Models library (the table in [Simulation Setup](https://github.com/altherwy/RFcovID/wiki/Simulation-Setup) page), none of the factors explain the order in the table above. Other factors like a person being athletic or a smoker are unfortunately unavailable in the library.


***

Those remarks, along with the results, emphasize two main points. First, they emphasize the feasibility of our approach to act as a foundation model for a monitoring and diagnostic device for pneumonia and COVID-19, which is the subject of this study. Second, they emphasize the need for further analysis and investigation to transform this study from a feasibility stage to a clinical experimentation stage, which is the subject of future work.