# Perception-Based Robotic Manipulation

## Objective

Enable a robot arm to perceive previously unseen objects through vision and language, and to carry out pick-and-place and similar manipulation tasks. The task is described in natural language, and the system locates the relevant objects in the scene and turns that understanding into arm motions.

## Context

This work was developed through the Nebius x Positronic Physical AI Competition, which included simulation and real-robot evaluations on a Franka FR3 arm.

## Pipeline (conceptual)

1. **Stereo camera input**: the scene is captured with a stereo camera, giving visual input and depth information.
2. **Open-vocabulary perception with foundation models**: Grounding DINO performs language-grounded object detection, and SAM segments the detected objects, so objects that were not seen before can be located.
3. **Language-conditioned task specification**: the manipulation goal, such as which object to pick and where to place it, is given in natural language.
4. **Vision-Language-Action (VLA) policy**: a VLA policy combines visual observations and the language instruction to generate the robot's actions.
5. **Simulation in a physics engine**: the pipeline is developed and tested in simulated environments before running on hardware.
6. **Real-robot evaluation on a Franka FR3 arm**: the system is evaluated on a physical Franka FR3 to check how it behaves with real sensors and objects.

## Tech stack

- ROS 2
- Python
- Docker
- Perception foundation models
- Vision-Language-Action (VLA) models

## Implementation and access

The implementation is private. Code and technical details are available under NDA on request.

For more of my work, see https://learn.futura-intelligence.com
