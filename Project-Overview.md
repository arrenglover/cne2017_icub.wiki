The neuromorphic iCub humanoid robot has the ability to move its eyes, head, neck, arms, torso and legs. ATIS event-based cameras are used in the eyes of the robot to produce a spiking visual system. We plan to show-case the low latency of the event-based cameras for in-the-loop robot control. The task will be to have the robot visually track an object and trace the object's trajectory in 3D space with its arm and hand.

The system overview includes the iCub YARP environment, which also can connect to the SpiNNaker boards for processing:

Stereo ATIS cameras ------> Event-based Object Detection ------> Disparity & Depth Calculation ------> Arm Movement

The following sub-projects have been defined:

## Project Pipeline:

Responsible: Arren, Enrico, Fernando, Chiara

Basic modules, or similar modules, exist to enable a basic system to be "quickly" developed. Once the modules are customised and connected a simple demo should be possible. Improvements from other sub-projects can then replace the detect methods to improve the robot performance.

## Biological Attention on SpiNNaker

Responsible: Daniel, Matteo

A gabor-filter approach to attention that runs on SpiNNaker has been made by Daniel. The detection method needs integration into the project pipeline and then testing.

## Ball tracking on Spinnaker

Responsible: Arren, Enrico

A particle-filter ball tracking algorithm already exists and can be immediately inserted into the project pipeline. Running the algorithm on the SpiNNaker allows particles to be processed in parallel - increasing speed and performance.

## Virtual Reality Datasets + NN Learning

Responsible: Michiel

Learning to detect a ball in a neural network requires lots of data. To increase the ease at which exemplar data can be produced we propose to put a virtual reality head-set on the robot, giving accurate depth and ground-truth values for learning algorithms.
