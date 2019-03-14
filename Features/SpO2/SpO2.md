On this page, the peripheral/pulseoxymetric oxygen saturation (SPO<sub>2</sub>) is explained. Thereby, the method of recording is described together with a demonstration of the simulation in the ES.

***

# SpO<sub>2</sub>

<p align="center">
    <img src="https://github.com/SIMLabHAW/SIMLab-Emergency-Simulator/wiki/pics/SPO2title.gif" alt="centered image" /> 
</p>

<p align=" justify">SPO<sub>2</sub> states the peripheral or pulseoxymetric oxygen saturation (S = saturation, p = peripheral, O<sub>2</sub> = oxygen). The oxygen saturation indicates how much of an individual's haemoglobin is bound to oxygen. It is described by the ratio of oxygenated haemoglobin compared to the total sum of haemoglobin and is therefore given in [%]. When monitoring a patient, this value helps to investigate whether the patient breathes effectively and how well its blood is transported through the body. Normal blood oxygen levels of a healthy individual are between 95 - 100%.</p>

<p align=" justify"> To find out more about normal blood oxygen level and how certain factors influence it, just follow this <a href="https://www.healthline.com/health/normal-blood-oxygen-level">link</a> </p>

## Pulse Oximetry 

<p align=" justify">Most commonly, SPO<sub>2</sub> is recorded by pulse oximetry. This is a non-invasive procedure which measures the pulse and oxygen saturation of the blood. Therefore, a small clip is attached to the patient's finger or ear lobe. Oximeters are based on the principles of spectrophotometry. This means that they take advantage of the ability of deoxygenated and oxygenated blood to absorb red and infrared light respectively. Hence, the resulting absorption waveform correlates to arterial blood saturation.</p>

<p align=" justify"> More information on the different uses, possible sources of error, and how to improve the application is to be found by following these links: </p>

* [pulse oximetry explanatory website](https://patient.info/doctor/pulse-oximetry)
* [pulse oximetry descriptive video](https://www.youtube.com/watch?v=2v3rae-73jc)

***

## Implementation of the Simulation of SPO<sub>2</sub> 
Depending on whether being logged on to the Emergency Simulator as trainer or trainee, the provided user-interfaces vary since both of the roles follow different interests when using the software. The specific sets of parameters regarding SPO<sub>2</sub> can be modified or controlled in order to achieve the best experience out of the simulation.

### Trainer view
<p align=" justify">The Trainer has several options to adjust the SPO<sub>2</sub> waveform. In order to turn on the simulation of SPO<sub>2</sub> displayed on the trainee's screen, the button to its left must be operated as demonstrated below.</p>
<img src="https://github.com/SIMLabHAW/SIMLab-Emergency-Simulator/wiki/pics/SPO2trainer.gif"/>

<p align=" justify">Changes to the SPO<sub>2</sub> can be done by either using the arrows next to the white selection box or by changing the value manually by entering the desired figure with characters. The modified value must then be confirmed by clicking the blue "OK" button on the top right of the screen as demonstrated on the <a href="https://github.com/SIMLabHAW/SIMLab-Emergency-Simulator/wiki/ECG">ECG</a> page, in chapter "Implementation of the Simulation of ECG". After confirming the selection, the simulation on the trainee's view is adapted accordingly.</p>

### Trainee view
The trainee's view on the SPO<sub>2</sub> simulation is shown below.
<img src="https://github.com/SIMLabHAW/SIMLab-Emergency-Simulator/wiki/pics/SPO2trainee.gif"/>

<p align=" justify">If the SPO<sub>2</sub> goes down to 85% or lower, the trainee is alerted by a red frame around the indicated value and an alarm tone as described in further detail on the <a href="https://github.com/SIMLabHAW/SIMLab-Emergency-Simulator/wiki/ECG">ECG</a> page, in chapter "Implementation of the Simulation of ECG". The critical value for the alarm signals can be modified by using the button on the bottom right. To get an overview of the other adjustment options, continue reading on the <a href="https://github.com/SIMLabHAW/SIMLab-Emergency-Simulator/wiki/General-Features">General Features</a> page.</p>

***
Related pages: 
* [ECG](https://github.com/SIMLabHAW/SIMLab-Emergency-Simulator/wiki/ecg)
* [EtCO<sub>2</sub>](https://github.com/SIMLabHAW/SIMLab-Emergency-Simulator/wiki/etco2)
<p style="page-break-after: always;">&nbsp;</p>