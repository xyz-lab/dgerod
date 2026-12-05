---
layout: post
tags: C++ kinematics OpenGL QT robotics simulation
---

# Application to simulate a RU link

The objective of the task was to simulate a in a generic environment the kinematics behavior of one revolute joint and one universal joint. It includes the simulation of the motions of the mechanism. 

![image](/blog/files/app-simulate-ru-link-1.png)

Therefore, I developed a GNU/Linux application in C++ and [QT](http://www.qt.io). The application was divided in three components: simulations, graphics and model importer.

![image](/blog/files/app-simulate-ru-link-2.png)

The simulation of the RU kinematics was done using [KDL](http://www.orocos.org/kdl) and a PTP movement using a polynomial 3 profile was created. For the visualization engine I used directly [OpenGL](https://www.opengl.org).

![image](/blog/files/app-simulate-ru-link-3.png)

Below you could a see video of the application that is upload in [my channel](https://www.youtube.com/channel/UCRX6SIvzNbPf7FUBhXc7iAw). And the code is stored in [GitHub](https://github.com/dgerod/simulate_RU_link).

<iframe id="video" src="https://www.youtube-nocookie.com/embed/gUnaLO5bWQI" 
    width="560" 
    height="315"
    frameborder="0" 
    allowfullscreen>
</iframe>

This code was a quick prototype developed due to a special requested, I did it in 25 hours of effective work. As it was I developed in my free time, it is not completed, for example the importer is missing.
