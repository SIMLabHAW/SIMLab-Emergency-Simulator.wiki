<p align=" justify"> In this page you will find a tutorial on how to install the Emergency Simulator application and how to make it ready for use in one or many devices. </p>

***

**PS: If you want to skip directly to the installation guide, then click [here](#installation-guide).**

## Requirements

<p align=" justify"> Before we dive into the installation procedure, it is important to understand what are the requirements to getting the Emergency Simulator working. </p> 

### 1) Devices 


<p align=" justify">  To run the ES you will need a device capable of functioning as a server, which in most applications translates to <i> computers </i> or <i> laptops </i> - although mobile phones are technically also capable of doing it.  </p>

<p align=" justify"> Despite being possible to operate the ES using a single device, for most cases a second device is also required, since the <i> first device will be used for the trainer and the second device for the trainee </i>. Of course, it is also possible to have multiple trainees, in that case, more than two devices are required. </p>

<p align=" justify"> Furthermore, to have access to the trainer's server, the trainee's device must be locally connected with the trainer's device. This can be achieved by connecting all trainees with the trainer via a WLAN hotspot. </p>

<p align=" justify"> In summation, the requirements for the devices are: </p>

* Two devices are required for _most_ applications
* The device connected as _trainer_ must be functioning as a _server_
* The device(s) of the _trainee(s)_ must be _locally connected_ to the _trainer's device_

### 2) Server

<p align=" justify"> First, consider most applications where one device is used for the trainer and the other for the trainee, as mentioned earlier. In this situation, the purpose of the trainer's device to function as a server is to 'serve' files to the trainee's device. That is, the ES does not need to be installed in the trainee's device since the data will be sent, or 'served', from the trainer's device. </p>
 
<p align=" justify"> To make the trainer's device function as a server, a software is required. There are many software available for this purpose, we recommend to use <a href="https://www.apachefriends.org/de/index.html" target="_blank">XAMPP</a>, since it is easy to install and to use. </p>

### 3) WLAN hotspot 

<p align=" justify"> For the trainee(s) to connect to the trainer's device, a local connection between the devices is required. One way of achieving this, is by connecting all devices via a WLAN hospot. The hotspot has to be originated from the trainer's device, since that's where the data is stored at. </p>

### 4) Browser

<p align=" justify"> Additionally to all other mentioned requirements, the browser used is also a factor to pay attention to. In general, any browser that is up-to-date will work, however, we recommend the following browsers:

* Mozilla Firefox
* Google Chrome
* Opera
* Microsoft Edge


## Installation guide

<p align=" justify"> This section is going to provide a step-by-step guide for getting the ES running smoothly in your devices. For the following guide, it is considered that the trainer and trainee are using different devices. It can also be, albeit not usual, that only one device is used for the entirely simulation (e.g. trainer and trainee on the same device). In this case, the procedure to get the ES running is the same, but the setup part meant for the trainee's device is/p>

### Standard setup
<p align=" justify"> The standard setup considers that one device is used for the trainer and the other (or others) for the trainee(s). </p>

<p align=" justify"> <b> To be done on the device used by the trainer: </b> </p>


<p align=" justify"> 1) Download the <a href="add link" target="_blank">Emergency Simulator.</a> </p>

**GIFS WILL BE ADDED.**

<p align=" justify"> 2) Rename the .zip file from 'SIMLab-Emergency-Simulator-master' to 'esim'. </p>

**GIFS WILL BE ADDED.**

<p align=" justify"> 3) Download <a href="https://www.apachefriends.org/de/index.html" target="_blank">XAMPP</a>  </p>

**GIFS WILL BE ADDED.**

<p align=" justify"> 4) Open folder named <i>'htdocs'</i> located inside XAMPP installation folder (probably C:\xampp\htdocs). </p>

**GIFS WILL BE ADDED.**

<p align=" justify"> 5) Copy the Emergency Simulator folder 'esim' and paste into the 'htdocs' folder. </p>

**GIFS WILL BE ADDED.**

<p align=" justify"> 6) Open XAMPP and run the modules 'Apache' and 'MySQL'. </p>

**GIFS WILL BE ADDED.**

<p align=" justify"> 7) Open your browser and type in <i> localhost/esim </i>, you will be in the Emergency Simulator logon page. <b>PS: ensure the browser is up-to-date. </b></p> 

**GIFS WILL BE ADDED.**

<p align=" justify"> Extra) For the trainee(s) to connect to the ES from a different device, they need to know the local IP address of the device running the server (i.e. in this case, the trainer). To find your local IP address, click <a href="https://www.whatismybrowser.com/detect/what-is-my-local-ip-address" target="_blank">here.</a> </p>


**GIFS WILL BE ADDED.**

<p align=" justify"> </b>  To be done on the device of each trainee: </b> </p> 

<p align=" justify"> For the trainee(s) to connect with the trainer from a different device, it is only required to know what is the local IP address of the device running XAMPP (i.e. the trainer's device). Having this information, open the browser and type in ('trainer_ip_address'/esim).

**GIFS WILL BE ADDED.**


