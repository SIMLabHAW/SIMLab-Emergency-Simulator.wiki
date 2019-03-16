This page provides a tutorial on how to convert this wiki to a PDF format file.

***
## Direct download 

<p align=" justify">  You can download a PDF file that was already generated following the procedure shown in this page. Please be aware that the file might be outdated if further changes to the wiki were done after this PDF was generated. </b> </p>

*  To download the PDF file, click [here](https://github.com/SIMLabHAW/SIMLab-Emergency-Simulator/wiki/pics/wikipdf.pdf). (File created on 15-Mar-19)


## Convert wiki to PDF tutorial

<p align=" justify"> Converting a github wiki to a PDF file is not a simple goal to accomplish. There are different ways of doing it, each one a little bit different and rather complicated at times. However, to facilitate this procedure for you, we put together a tutorial that exemplifies this process in the simplest form we could find. </p> 

<p align=" justify"> 1) Download <a href="https://git-scm.com/downloads">Git.</a> and install it by following the setup wizard. </p>

<p align="center">
    <img src="https://github.com/SIMLabHAW/SIMLab-Emergency-Simulator/wiki/pics/git_install2.gif" alt="centered image" /> 
</p>

<p align=" justify"> 2) Download the installer of <a href="https://nodejs.org/en/download/">Node.js</a> and install it by following the setup wizard. </p> 

<p align="center">
    <img src="https://github.com/SIMLabHAW/SIMLab-Emergency-Simulator/wiki/pics/install_nodejs.gif" alt="centered image" /> 
</p>

<p align=" justify"> 3) Open command window:</p> 

* For Windows users type 'command prompt' in the windows search 
* For Mac users open the 'Terminal' application 

<p align=" justify"> 4) Install the Wkhtmltopdf tool for converting the wiki to html. For that, type the following in the command prompt: </p>

> npm install -g github-wikito-converter

<p align=" justify"> 5) Clone the SIMLAB-Emergency-Simulator wiki repository, by typing the following in the command prompt: </p>

> git clone https://github.com/SIMLabHAW/SIMLab-Emergency-Simulator.wiki.git


<p align=" justify"> 6) After step 5, a folder named 'SIMLab-Emergency-Simulator.wiki' will have been created in the directory shown in the command prompt line. </p>

<p align="center">
    <img src="https://github.com/SIMLabHAW/SIMLab-Emergency-Simulator/wiki/pics/command_prompt.PNG" alt="centered image" /> 
</p>

<p align=" justify"> 7) In the command prompt convert the wiki to a html document, by typing: </p>

> gwtc SIMLab-Emergency-Simulator.wiki

<p align=" justify"> 8) After step 7, a html document will have been created in the same folder as the cloned wiki. Go to <a href="https://html2pdf.com/">this website</a> and upload the html file (probably named 'Documentation.html'). </p>

<p align=" justify"> 9) Once the html document is uploaded to the website, it will convert to PDF. Simply click on it to download the PDF file. </p>


***

<p align=" justify"><b>OBS: To ensure that the 'Home' page of this wiki is included in the PDF, an extra home page named 'Home-page' is created. This has to be done because the tool considers the original 'Home' page as not part of the content and ignores it. Therefore, it is crucial to <i>not delete</i>  and always update both 'Home' and 'Home-page' in this wiki.</b></p>

<p style="page-break-after: always;">&nbsp;</p>
