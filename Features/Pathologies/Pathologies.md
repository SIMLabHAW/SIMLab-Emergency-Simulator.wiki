On this page the simulated pathologies are introduced individually by giving a brief overview of the pathologies. The related changes in the ECG, SPO<sub>2</sub>, and etCO<sub>2</sub> are described accordingly. For further information, references are linked.

***

# Simulated pathologies
<p align=" justify">The ES provides different pathologies which can be simulated when selected by the trainer. This includes asystole, junctional rhythm, ventricular tachycardia, atrial fibrillation, atrioventricular block (AV block 3), and elevation of the ST segment of the ECG (ST elevation). In order to select and apply one of these simulations, the trainer must open the pathology dropdown menu by clicking the currently displayed signal (default: sinus rhythm) in the upper right and select the regarding pathology. As always, the selection must be confirmed by pressing the blue "OK" button. In addition, COPD can be simulated. Regarding the ES training, the immediate treatment of the given pathologies involve high quality CPR and air way management.</p>

## Asystole
<p align=" justify">Asystole is the most serious form of cardiac arrest. Due to the absence of ventricular contractions both electrically and mechanically, the ECG displays no activity. Therefore, Asystole is also referred to as "flat line". This pathology is a lethal heart arrhythmia which requires immediate actions. </p>

For more information on asystole, follow the links below:
* [read more about asystole](https://www.practicalclinicalskills.com/asystole)
* [short fact summary of asystole](https://www.youtube.com/watch?v=Ec-fINk5hMA)
* [asystole explained in detail](https://www.youtube.com/watch?v=mYtKqRVjbkE)

<p align=" justify">When asystole is selected in the trainer view, the heart rate, SPO<sub>2</sub>, etCO<sub>2</sub>, and respiration rate are automatically set to zero as to be seen in the image below. However, even when selecting one of the provided pathologies, the values can still be adjusted manually by using the input fields if necessary.</p>  
<p align="center">
    <img src="https://github.com/SIMLabHAW/SIMLab-Emergency-Simulator/wiki/pics/pathologies/Asystole.gif" alt="centered image" /> 
</p>

## Junctional Rhythm

<p align=" justify">Junctional rhythm occurs whenever the sinoatrial node does no longer pace the rhythm of the heart and instead the atrioventricular node takes control. This pathology arises if there is a blockage somewhere along the regular pacemaking pathway or the atrioventricular junctional pacemaker exceeds that of the sinus node. </p>

For more information on junctional rhythm, follow the links below:
* [get an overview of junctional rhythm](https://litfl.com/accelerated-junctional-rhythm-ajr/)
* [junctional rhythm explained easy and simple](https://www.youtube.com/watch?v=tGYaAsoSvSg)

<p align=" justify">When junctional rhythm is selected in the trainer view of the ES, the heart rate is automatically set to 40 bpm, the SPO<sub>2</sub> value remains at 97 % while etCO<sub>2</sub> is decreased to 30 mmHg, and the respiration rate is increased to 18. The non-invasive blood pressure (NIBP) is set to 70/30 mmHg. The diagnose involves a missing P wave in the ECG signal. </p>

<p align="center">
    <img src="https://github.com/SIMLabHAW/SIMLab-Emergency-Simulator/wiki/pics/pathologies/JunctionalRythm.gif" alt="centered image" /> 
</p>

## Ventricular Tachycardia
<p align=" justify">Ventricular tachycardia is caused by abnormal electrical signals in the ventricles and results in a heart rhythm disorder. In addition, the ventricles are not in sync with the upper chambers. The heart beats faster than normal and in this case usually exceeds 100 bpm. The symptoms of ventricular tachycardia range from brief elevated heart beat to dizziness, and even loss of consciousness.
</p>

For more information on ventricular tachycardia, follow the links below:
* [an overview of ventricular tachycardia](https://www.mayoclinic.org/diseases-conditions/ventricular-tachycardia/symptoms-causes/syc-20355138)
* [more information about ventricular tachycardia](https://www.youtube.com/watch?v=8Pe_OoB7vok)

<p align=" justify">When ventricular tachycardia is selected in the trainer view of the ES, the heart rate is automatically increased to 180 bpm, the SPO<sub>2</sub> remains constant at 97%, etCO<sub>2</sub> is set to 35 mmHg together with an elevated respiration rate of 18. NIBP remains at a healthy value of 120/80 mmHg. The ECG waveform is reduced to broad QRS complexes.</p>

<p align="center">
    <img src="https://github.com/SIMLabHAW/SIMLab-Emergency-Simulator/wiki/pics/pathologies/VentricularTachycardia.gif" alt="centered image" /> 
</p>

## Ventricular Fibrillation
<p align=" justify">Ventricular fibrillation is a pathology in which the heart quivers instead of pumping. It is caused by irregular and disorganised electrical activity in the ventricles and is a type of cardiac arrhythmia. It results in an accelerated heart beat up to 500bpm followed by cardiac arrest together with loss of consciousness and pulse. When it comes to ventricular fibrillation, the ECG indicates rapid unformed QRS complexes without clear P waves. </p>

For more information on ventricular fibrillation, follow the links below:
* [get an overview of ventricular fibrillation](https://litfl.com/ventricular-fibrillation-vf-ecg-library/)
* [ventricular fibrillation explained simple and easy](https://www.youtube.com/watch?v=F_I-NTAweE4)

<p align=" justify">When ventricular fibrillation is selected in the trainer view of the ES, the heart rate is automatically set to 250 bpm while the values for SPO<sub>2</sub>, etCO<sub>2</sub>, and respiration rate are decreased to zero. However, as the algorithm for peak detection is not fully developed at this point, the simulator detects a heart rate in the demonstrated trainee view every here and there. The ECG wave solely consists of hardly identifiable rapid sequential QRS complexes. NIBP indicates no activity and is therefore set to 0/0 mmHg.</p>

<p align="center">
    <img src="https://github.com/SIMLabHAW/SIMLab-Emergency-Simulator/wiki/pics/pathologies/VentricularFibrillation.gif" alt="centered image" /> 
</p>

## Atrial Fibrillation
<p align=" justify">Atrial fibrillation is the most common serious abnormal heart rhythm and is characterized by irregular and often rapid heart beat between 100 -175 bpm. It is caused by an irregular and chaotic activity of the atria. The symptoms are not always obvious and may only occur during short periods of time. The associated ECG waveform indicates no P waves and an abnormal ventricular activity rate.</p>

For more information on atrial fibrillation, follow the links below:
* [get an overview of atrial fibrillation](https://www.mayoclinic.org/diseases-conditions/atrial-fibrillation/symptoms-causes/syc-20350624)
* [atrial fibrillation explained](https://www.youtube.com/watch?v=HyQjpQf_eME)

<p align=" justify">When atrial fibrillation is selected in the trainer view of the ES, the heart rate is automatically increased to 110 bpm while the SPO<sub>2</sub> value is decreased to 96%. EtCo<sub>2</sub> and respiration rate remain at 36 mmHg and 12 respectively. The associated ECG shows no distinguishable P or T waves. The SPO<sub>2</sub> waveform indicates irregular accelerated cycles. NIBP is adjusted to an abnormal value of 100/60 mmHg.</p>

<p align="center">
    <img src="https://github.com/SIMLabHAW/SIMLab-Emergency-Simulator/wiki/pics/pathologies/AtrialFibrillation.gif" alt="centered image" /> 
</p>

## AV Block 3
<p align=" justify">The third degree atrioventricular block (AV block 3), complete heart block, or AV dissociation is a type of heart block where no conduction between atria and ventricles takes place. This causes a complete blockage of the ventricles and may result in a cardiac arrest. The related ECG shows no association between the P waves and the QRS complexes. </p>

For more information on the AV block 3, follow the links below:
* [get an overview of atrioventricular blocks](https://ecgwaves.com/atrioventricular-av-block-ecg-blocks/)
* [heart blocks, anatomy and ECG reading](https://www.youtube.com/watch?v=ZEjmGY6PG0U)

<p align=" justify">When AV block 3 is selected in the trainer view of the ES, the values of the heart beat, SPO<sub>2</sub>, etCO<sub>2</sub>, and NIBP remain at the same numbers as for the healthy sinus rhythm. Only the respiration rate is increased to 15. Nevertheless, the ECG shows randomly and independently occurring P waves and QRS complexes as cased by a realistic model. The SPO<sub>2</sub> waveform displays slower clocked cycles.</p>

<p align="center">
    <img src="https://github.com/SIMLabHAW/SIMLab-Emergency-Simulator/wiki/pics/pathologies/AVBlock3.gif" alt="centered image" /> 
</p>

## ST Elevation
<p align=" justify">ST elevation is a pathology whereby the ST segment of an ECG is abnormally high above the baseline. The causes vary from myocardial infarction to ventricle paced rhythm.
</p>

For more information on ST elevation, follow the links below:
* [an overview of ST elevation](https://litfl.com/st-segment-ecg-library/)
* [ST elevation song](https://www.youtube.com/watch?v=PmWtAnlgDrs)

<p align=" justify">When ST elevation is selected in the trainer view of the ES, all input values remain the same as in a healthy sinus rhythm. Solely the ECG signal changes to a signal with an elevated ST signal.
</p>

<p align="center">
    <img src="https://github.com/SIMLabHAW/SIMLab-Emergency-Simulator/wiki/pics/pathologies/STElevation.gif" alt="centered image" />
</p>

## COPD
<p align=" justify">Chronic pulmonary disease or COPD which complicates the breathing activity. It is a long-term disease which often gets worse over time and is characterised by inflammation and severe limitation of airflow passing through the lungs. 
</p>

For more information on COPD, follow the links below:
* [overview of COPD](https://www.mayoclinic.org/diseases-conditions/copd/symptoms-causes/syc-20353679)
* [COPD explained](https://www.youtube.com/watch?v=T1G9Rl65M-Q)

<p align=" justify">In order to activate the modification of the etCO<sub>2</sub> wave according to how it would appear when affected by a COPD, the trainer must switch on the button on the right of the etCO<sub>2</sub> input field as demonstrated below. The signal is adapted immediately.</p>

<p align="center">
    <img src="https://github.com/SIMLabHAW/SIMLab-Emergency-Simulator/wiki/pics/pathologies/COPD.gif" alt="centered image" />
</p>


***

Related pages: 
* [ECG](https://github.com/SIMLabHAW/SIMLab-Emergency-Simulator/wiki/ecg)
* [EtCO<sub>2</sub>](https://github.com/SIMLabHAW/SIMLab-Emergency-Simulator/wiki/EtCO2)
* [SPO<sub>2</sub>](https://github.com/SIMLabHAW/SIMLab-Emergency-Simulator/wiki/SPO2)
* [CPR and Defibrillation](https://github.com/SIMLabHAW/SIMLab-Emergency-Simulator/wiki/CPR-and-Defibrillation)

<p style="page-break-after: always;">&nbsp;</p>