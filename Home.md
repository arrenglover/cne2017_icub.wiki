The neuromorphic iCub humanoid robot has the ability to move its eyes, head, neck, arms, torso and legs. ATIS event-based cameras are used in the eyes of the robot to produce a spiking visual system. We plan to show-case the low latency of the event-based cameras for in-the-loop robot control. The task will be to have the robot visually track an object and trace the object's trajectory in 3D space with its arm and hand.

The system overview includes the iCub YARP environment, which also can connect to the SpiNNaker boards for processing:

Stereo ATIS cameras -> Event-based Object Detection -> Disparity & Depth Calculation -> Arm Movement

![Project Overview](https://lh3.googleusercontent.com/QySG_VzGpNtGEjIKDrFeBvZBDlc53PbiEue9QT2LfBKLKOCv3FUjiEPJmZSaYLkg9Z4IF9L_HFicQ_f3lz_oumH9SsYmJZemrnQRRgm56wiVNMB9i1lIdRmPDeIPkeEfX7M5qQ)


The following sub-projects have been defined:

## Project Pipeline:

Responsible: Chiara, Arren, Enrico 

Basic modules, or similar modules, exist to enable a basic system to be "quickly" developed. Once the modules are customised and connected a simple demo should be possible. Improvements from other sub-projects can then replace the detect methods to improve the robot performance.

**Results:** the vArmTracing module was created and tested on the icub simulator and real robot. The module allows any AER input representing the location of the target and controls the arm to move to that position. Mono camera was used assuming the target is a fixed distance from the cameras. The particle filter ball tracking is used as a baseline to provide a target.

[VIDEO](https://goo.gl/photos/rAafMnVnEXvR4Yr39)

* TODO: faster arm motion
* TODO: add a stereo input to the module to compute depth correctly.
* TODO: add a measurement of the error between target and arm location.

## Biological Attention on SpiNNaker

Responsible: Daniel, Matteo

A gabor-filter approach to attention that runs on SpiNNaker has been made by Daniel. The detection method needs integration into the project pipeline and then testing.

**Results:** the SpiNNaker attention module replaced the ball tracking module, integrating into the project pipeline without further modification. The filter was tuned to a 'vertical' stimulus allowing the robot to track a non-ball object. The SpiNNaker requires some 'energy integration' and the output of the target position is sporadic.

[VIDEO](https://goo.gl/photos/PecauA89oQZkH7SG9)

* TODO: a more consistent position signal
* TODO: testing with various object types

## Virtual Reality Datasets + NN Learning

Responsible: Michiel

Learning to detect a ball in a neural network requires lots of data. To increase the ease at which exemplar data can be produced we propose to put a virtual reality head-set on the robot, giving accurate depth and ground-truth values for learning algorithms.

**Results:** the vive was found to produce an artificial "flashing" stimulus due to the screen refresh rate. A mobile phone with VR goggles only triggered events due to object motion. The VR headset was put on the robot and the ball tracking algorithm was used to have the robot trace the path of the virtual ball with its arm.

![iCub in a virtual reality world](https://lh3.googleusercontent.com/kNgJoX5NuyB9kd1PbDEIZW6ghx-T9k9BSeSbioZDwLzFvHp-55oSWNJFgcI-UbKJ3BlztxJ-sPHZN1lHk-zCXwF1T7rRqWYVvVUV0An5JcfzaKo2Vn5ia_nWnqhx4AM0wayCrw)

[VIDEO](https://goo.gl/photos/2BnW9VWSxJ6rnJLn9)

* TODO: produce a variety of videos with different objects and motions, recorded the ATIS output.
* TODO: use the data with the NN learning algorithms and chips.

## Particle Filter on Spinnaker

Responsible: Alan, Arren

A particle-filter ball tracking algorithm already exists and can be immediately inserted into the project pipeline. Running the algorithm on the SpiNNaker allows particles to be processed in parallel - increasing speed and performance.

**Results:** The layout of the graph was planned and developed to convert the CPU based algorithm to work on the distributed SpiNNaker platform. The data passing will be tested before testing the algorithm proper.

![Graph Representation](https://lh3.googleusercontent.com/Z7feWHqJgXw4MoOCayglCCPd-wUyRqgbWJWHxS2BNVMCMAZtMvWnZpkGJXI5IDfW09YLohD5kpPVmtb696_EKZgl6j2N-aB7EZEmndH4YjI40VHHyEYeIkjnFV5W1GX6PI8pyQ)

* TODO: test and update the spinnlink to increase data throughput


