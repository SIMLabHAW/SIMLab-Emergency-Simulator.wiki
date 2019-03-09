<p align=" justify"> As discussed in <a href="https://github.com/SIMLabHAW/SIMLab-Emergency-Simulator/wiki/Project-history">this</a> page, the current Emergency Simulator has many new features when compared to its previous version of 2018. That being so, this page describes the most relevant modifications and new features of to the ES application.  </p>

***

## ECG curve

* Curve is now coupled with the value of the heart rate
* Curve can now change dynamically (e.g. over 2 min)
* ECG duration is now based on HF

<p align=" justify"> To get detail information about the ECG functionality, click <a href="https://github.com/SIMLabHAW/SIMLab-Emergency-Simulator/wiki/ECG">here</a> . </p>


## SpO<sub>2</sub>

* Curve coupled with the ECG curve (in pulse wave design)
* Curve can change dynamically (e.g. over 2 min)
* Wave gets shallower

To get detail information about the SpO<sub>2</sub> functionality, click [here](SpO2).

## EtCO<sub>2</sub>

* Length of the curve coupled to the respiratory rate
* Height of the curve coupled to the EtCO<sub>2</sub> value
* Values are cut off above 50mmHg
* Improved capnogram 
* EtCO<sub>2</sub> measurements are now shown
* Respiratory rate is now shown

To get detail information about the EtCO<sub>2</sub> functionality, click [here](EtCO2).

##  Sound effects

* Sound of ECG enabled only when SpO<sub>2</sub> is not connected
* ECG / SpO<sub>2</sub> sound volume change in 10% steps
* Sound off option enabled
* ECG-peak sound enabled
* SpO<sub>2</sub>-peak sound enabled (based on SpO<sub>2</sub> max value)
* NIBP sound enabled
* SpO<sub>2</sub> sound now has higher priority than ECG sound
* SpO<sub>2</sub> sound frequency decreases for lower frequencies
* Below 40% of SpO<sub>2</sub> no sound is available now
* EtCO<sub>2</sub> with no sound (only with alarm)
* Sound of Non-Invasive blood pressure measurement enabled

## Alarm features

* Alarm boundaries can be changed for each value

To get an overview of the alarms configuration, click [here](General-Features).

## General items

* ES logo created
* User logon page redesigned
* Trainer view and trainee view redesigned
* Clock for logged on time created
* PDF export created
* Measurement module created
* Alarm management module created
* Sound module created
* Alarm sound created
* NIBP history created
* Screenshot button created
* Freeze curve option created
* CPR option created

## Non-Invasive Blood Pressure (NIBP)

* Start-button for manual measurement
* Device measures once and shows the value
* Possibility to choose different time of measurements
* Show systolic and diastolic values
* Countdown until next NIBP measurement occurs
* Show NIBP systolic and diastolic values
* Average arterial pressure value available

## (New) Defibrillator feature

* Show and choose energy level
* Frequency shifting while defibrillator loads
* Loading time depending on energy level
* Sound indication for shocks when ready to apply
* Automatic discharge if no shock is given after 30s
* Synchronized defibrillator with the R peak

## (New) Pacer feature

* Choose frequency (Hz) and energy (mA)
* If output threshold reached, QRS complex paced
* Deliver the rate of the pacing
* Show ECG peak in front of the QRS complex


## (New) Pathologies

* AV Block 3
* ST Elevation

Click [here](Pathologies) to see more about the new and the other pathologies present in the ES.

***

<p align=" justify"> To get detail information about the ES features functionality, click <a href="https://github.com/SIMLabHAW/SIMLab-Emergency-Simulator/wiki/Features">here</a> . </p>

Related pages:

* [Current Version](Current-Version)

* [Contribute](Contribute)