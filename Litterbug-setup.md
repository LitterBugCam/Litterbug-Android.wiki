Welcome to the Litterbug-Android wiki!
Litterbug-android is an android version of Litterbug which is composed of :
*  [LitterBug-Algorithm](https://github.com/LitterBugCam/LitterBug-Algorithm)
Is a C++ the algorithm for detecting litter in public places(running for now on PC and Raspberry PI3). To have it running, just follow the Readme.

* [Litterbug-Client](https://github.com/LitterBugCam/Litterbug-Client):
A python script responsible for communication between the Litterbug-client and the [Litterbug-Server](https://github.com/LitterBugCam/Litterbug-Server), using AWS S3, RDS services.

Litterbug-Client run as a service and in the same directory as LitterBug-Algorithm executable.
* For an easy quick running of Litterbug use the  [Litterbug-docker](https://github.com/LitterBugCam/Litterbug-docker) repo, and run it using docker. Or just compile Litterbug-Algorithm, then run the Litterbug-client script as :


`python AWSIOT_Client.py`
