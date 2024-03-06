This project contains a web server which accepts DICOM images and processes them with an ML model. It is generally intended to be run inside a container, and other processes can have the ML model run on their DICOM images by submitting them through an HTTP POST request.

Current models implemented are:  
* [Mirai](https://github.com/reginabarzilaygroup/Mirai/wiki)  
* [Sybil](https://github.com/reginabarzilaygroup/Sybil/wiki)

Containers are published on [Docker Hub](https://hub.docker.com/u/mitjclinic)


***


Recommended reading order for pages on this wiki:
1. [Home]()  
2. [Setup](Setup)   
3. [Making Predictions](Making-Predictions)   
4. [API Reference](API-Reference)   
  
 
  
