On this page capnometry  (diagram of EtCO<sub>2</sub>) is explained. Thereby, the method of recording is described together with how the simulation was implemented. Links for further information are included.

***

# EtCO<sub>2</sub>

<p align="center">
    <img src="https://github.com/SIMLabHAW/SIMLab-Emergency-Simulator/wiki/pics/EtCO2title.gif" alt="centered image" /> 
</p>

<p align=" justify">EtCO<sub>2</sub> specifies the level of carbon dioxide released at the end of expiration (Et = end-tidal, CO<sub>2</sub> = carbon dioxide). When monitoring a patient, this value helps to evaluate the state of the aerobic metabolism, the quality of spontaneous breathing, and for the purpose of ES most importantly: efficacy of a reanimation.</p>

## Capnometry
<p align=" justify">Capnometry is a measuring and monitoring method which determines the carbon dioxide concentration or partial pressure in the respiratory gases of a patient. Hence, the waveform of a capnogram provides information about various respiratory and cardiac parameters as for example the partial pressure in the arterial blood.</p>

For more information on end tidal capnography, just follow these links:
* [end tidal capnography explained simple and easy](https://www.youtube.com/watch?v=XvKmdNJpI4k)
* [capnography for paramedics](http://emscapnography.blogspot.com)

***

## Implementation of the Simulation of EtCO<sub>2</sub> 
### Trainer view
<p align=" justify">The trainer has many options to modify the simulation of the EtCO<sub>2</sub> displayed on the trainee's screen. In order to initiate the simulation for the trainee, the switch on the left hand side of the diagram must be switched on as demonstrated below.</p>
<img src="https://github.com/SIMLabHAW/SIMLab-Emergency-Simulator/wiki/pics/EtCO2trainer.gif"/>

<p align=" justify">To change the mean value of EtCO<sub>2</sub> or the respiration rate, the arrows next to the input field can be used to increase or decrease as pleased. Alternatively, the desired values can be entered manually as shown on the <a href="https://github.com/SIMLabHAW/SIMLab-Emergency-Simulator/wiki/ECG">ECG</a> page, in chapter "Implementation of the Simulation of ECG". Any change in input must be confirmed by pushing the "OK" button in the top right corner in order to also simulate the change in the presented waveform. </p>
<p align=" justify">Furthermore, the trainer view provides the option to actuate a <b>c</b>hronic <b>o</b>bstructive <b>p</b>ulmonary <b>d</b>isease (COPD). Therefore, the button on the right hand side of the input fields for the respiration values must be activated as to be seen below.</p>
<img src="https://github.com/SIMLabHAW/SIMLab-Emergency-Simulator/wiki/pics/EtCO2COPD.gif"/>

### Trainee view
The simulation of the trainee's view is shown below.
<img src="https://github.com/SIMLabHAW/SIMLab-Emergency-Simulator/wiki/pics/EtCO2trainee.gif"/>
<p align=" justify">If the EtCO<sub>2</sub> value drops below 30mmHg or the respiration rate exceeds 25, the trainee is alerted by a red frame around the simulated characters and occurring alarm tone. This simulation is performed in the same way for critical ECG and SPO<sub>2</sub> values. An example thereof is visualised on the <a href="https://github.com/SIMLabHAW/SIMLab-Emergency-Simulator/wiki/ECG">ECG</a> page, in chapter "Implementation of the Simulation of ECG".</p>

***

Related pages:
* [ECG](https://github.com/SIMLabHAW/SIMLab-Emergency-Simulator/wiki/ecg)
* [SpO<sub>2</sub>](https://github.com/SIMLabHAW/SIMLab-Emergency-Simulator/wiki/spo2)
<p style="page-break-after: always;">&nbsp;</p>