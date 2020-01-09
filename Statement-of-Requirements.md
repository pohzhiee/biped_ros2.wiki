# Problem Statement
CCTV monitoring is an effective way to maintain security. However, setting up a robust CCTV monitoring system over an extended area is quite expensive. Hence, stationary CCTV cameras are usually complemented by security personnel patrols.

It is believed that these patrols could be better done by a robot instead, and many such examples have already been demonstrated, such as SMP robotics' S5.2 Security Patrol Robot [[1]](https://smprobotics.com/products_autonomous_ugv/security-patrol-robot/), Singapore Police's patrol robot [[2]](https://www.youtube.com/watch?v=It2L9Vxrp_o), and OTSAW's O-R3 outdoor security robot [[3]](http://www.otsaw.com/o-r3-security-robot/).

These robots commonly use 4-wheeled robots with all-terrain tires such they they are able to move in any kind of terrain. However, these wheeled robots are not able to deal with any discontinuity of terrain such as stairs, and as such are not suitable to patrol multi-storey buildings such as office buildings, condominiums, shopping malls, etc.

As such, it is proposed that a robot which is able to deal with any discontinuity in terrain is to be designed such that it could be used in more cases. Such a robot should be capable of moving around potholes, stairs, floor full of items, etc. 

This robot should be capable of being remote controlled from the monitor room, such that in the event of some suspicious activity happening, security personnel do not need to personally leave the monitor room to investigate certain suspicious activity around the premises, which allows for fewer security personnel being hired per premise.

# Statement of Requirements
As such, the following statement of requirements is determined to be able to satisfy the needs of the robot. The following requirements are sorted in descending order of priority (highest priority first, lowest priority last).
1. Able to traverse almost any terrain, including grass, sand, road, slippery floors, floor full of items, stairs and holes
2. Able to operate continuously for 1 hour without fault 99.9% of the time
3. Avoid any obstacles while moving
4. Pass through corridors of 60cm width
5. Able to self recover from being stuck without needing any human assistance (note that in legged robots this may mean recovering from a fall)
6. High resolution wide angle camera on board for proper monitoring of any scenes
7. Speaker and mic onboard to allow communication with monitor room
8. Easy control interface such that anybody can operate with at most 1 hour of training
9. Able to operate continuously for at least 4 hours before needing to charge
10. Able to move at around normal human speed (around 1-1.5m/s)
11. 3 year total cost less than 35,000USD (Based on security guard salary of around 1500SGD per month)