This page contains instructions on how to run the iCub peripersonal space representation (using this [repository](https://github.com/robotology/peripersonal-space)) jointly with relevant WYSIWYD modules.  

## Dependencies
- [YARP](https://github.com/robotology/yarp)
- [iCub](https://github.com/robotology/icub-main)
- [icub-contrib-common](https://github.com/robotology/icub-contrib-common)
- [objectsPropertiesCollector](http://wiki.icub.org/brain/group__objectsPropertiesCollector.html) (OPC): optional for running with real robot.
- [WYSIWYD](https://github.com/robotology/wysiwyd): optional for running with PPS. In particular, the following modules are required:
	- *opcPopulater*: to create fake objects in OPC
	- *sensationManager*
	- *homeostasis*
	- *allostaticController*
	- *behaviorManager*
	- *kinectServer*
	- *referenceFrameHandler*