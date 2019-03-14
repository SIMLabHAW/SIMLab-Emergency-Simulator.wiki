<p align=" justify"> In this page you will find a tutorial on how do the necessary setup to get the Emergency Simulator ready to use. This page does not focus on how to start a simulation session, for that click <a href="https://github.com/SIMLabHAW/SIMLab-Emergency-Simulator/wiki/How-to-guide" target="_blank">here.</a>  </p>

***

**P.S: If you want to skip directly to the installation guide, then click [here](#installation-guide).**

## Requirements

<p align=" justify"> Before we dive into the installation procedure, it is important to understand what are the requirements to getting the Emergency Simulator working. </p> 

### 1) Devices 


<p align=" justify">  To run the ES you will need a device capable of functioning as a server, which in most applications translates to <i> computer </i> or <i> laptop. </i> </p>

<p align=" justify"> Despite being possible to operate the ES using a single device, in most applications a second device is also required, since normally <i> one device is used for the trainer and another device for the trainee</i>. It is possible to have multiple trainees in the same session, to more about this click <a href="https://github.com/SIMLabHAW/SIMLab-Emergency-Simulator/wiki/How-to-guide" target="_blank">here.</a>   </p>

<p align=" justify"> Furthermore, to have access to the trainer's server, the trainee's device must be locally connected with the trainer's device. This can be achieved by connecting all trainees with the trainer via a WLAN hotspot. </p>

<p align=" justify"> In summation, the requirements for the devices are: </p>

* Two devices are required for _most_ applications
* The device connected as _trainer_ must be functioning as a _server_
* The device(s) of the _trainee(s)_ must be _locally connected_ to the _trainer's device_

### 2) Server

<p align=" justify"> Consider most applications where one device is used for the trainer and another for the trainee, as mentioned earlier. In this situation, the purpose of the trainer's device as a server is to 'serve' files to the trainee's device. That is, the trainee's device will be 'served' data from the trainer's device, thereby not requiring any setup in their device to use the ES. </p>
 
<p align=" justify"> To make the trainer's device function as a server, a software is required. There are many software available for this purpose, we recommend to use <a href="https://www.apachefriends.org/de/index.html" target="_blank">XAMPP</a>, since it is easy to install and to use. </p>

### 3) WLAN hotspot 

<p align=" justify"> For the trainee(s) to connect to the trainer's device, a local connection between the devices is required. One way of achieving this, is by connecting all devices via a WLAN hospot. The hotspot has to be originated from the trainer's device, since that's where the data is stored at. </p>

### 4) Browser

<p align=" justify"> The browser used is also a factor to pay attention to. In general, any browser that is up-to-date will work to run the ES, however, we recommend the following browsers:

* Mozilla Firefox
* Google Chrome
* Opera
* Microsoft Edge


## Installation guide

<p align=" justify"> This section is going to provide a step-by-step guide for getting the ES running smoothly in your devices.  </p>

### For the trainer's device:

<p align=" justify"> 1) Download the <a href="https://github.com/SIMLabHAW/SIMLab-Emergency-Simulator/releases">Emergency Simulator</a> source code.</p>

<p align="center">
    <img src="https://github.com/SIMLabHAW/SIMLab-Emergency-Simulator/wiki/pics/download_esim.gif" /> 
</p>

&nbsp;

<p align=" justify"> 2) Rename the .zip file from 'SIMLab-Emergency-Simulator-1.0' to 'esim'. </p>

<p align="center">
    <img src="https://github.com/SIMLabHAW/SIMLab-Emergency-Simulator/wiki/pics/rename_esim2.gif" /> 
</p>

<p align=" justify"> 3) <a href="https://www.apachefriends.org/download.html" target="_blank">Download</a> and install XAMPP. </p>

* For Windows:

<p align="center">
    <img src="https://github.com/SIMLabHAW/SIMLab-Emergency-Simulator/wiki/pics/xampp_windows.PNG" /> 
</p>

* For Linux:

<p align="center">
    <img src="https://github.com/SIMLabHAW/SIMLab-Emergency-Simulator/wiki/pics/xampp_linux.PNG" /> 
</p>

* For Mac:

<p align="center">
    <img src="https://github.com/SIMLabHAW/SIMLab-Emergency-Simulator/wiki/pics/xampp_mac.PNG" /> 
</p>


* To install, simply open the downloaded installer and follow the installation wizard (just click next in all options).

&nbsp;

<p align="center">
    <img src="https://github.com/SIMLabHAW/SIMLab-Emergency-Simulator/wiki/pics/xampp_installation.PNG" /> 
</p>
&nbsp;

<p align=" justify"> 4) Open folder named <i>'htdocs'</i> located inside XAMPP installation folder (probably C:\xampp\htdocs) and paste the Emergency Simulator folder 'esim' into it. </p>

<p align="center">
    <img src="https://github.com/SIMLabHAW/SIMLab-Emergency-Simulator/wiki/pics/copy_esim.gif" /> 
</p>

&nbsp;

<p align=" justify"> 5) Open XAMPP and run the modules 'Apache' and 'MySQL'. </p>

<p align="center">
    <img src="https://github.com/SIMLabHAW/SIMLab-Emergency-Simulator/wiki/pics/run_xampp.gif" /> 
</p>

&nbsp;

<p align=" justify"> 6) Open your browser and type in <i> localhost/esim </i>, you will be directed to the Emergency Simulator login page.</p> 

<p align="center">
    <img src="https://github.com/SIMLabHAW/SIMLab-Emergency-Simulator/wiki/pics/type_in.gif" /> 
</p>


<p align=" justify"> 7) Now that the ES is up and running the last step is to find your local IP address by clicking <a href="https://www.whatismybrowser.com/detect/what-is-my-local-ip-address" target="_blank">here.</a> Your local IP address is necessary for the trainee(s) to connect to the simulation. </p>

### For the trainee's device:

<p align=" justify"> Normally the trainee(s) will connect to the ES from a different device than the trainer's device. Therefore, the only requirement is to know what is the local IP address of the server running the ES (i.e. the local IP address of the trainer in the example of this tutorial). Having this information, open the browser of choice and type <i>server_ip_address/esim</i> to be directed to the ES login page: </p>

<p align="center">
    <img src="https://github.com/SIMLabHAW/SIMLab-Emergency-Simulator/wiki/pics/type_in_ip.gif" /> 
</p>

***

Related pages:

* [How-to guide](How-to-guide)
* [FAQ](FAQ)

<p style="page-break-after: always;">&nbsp;</p>