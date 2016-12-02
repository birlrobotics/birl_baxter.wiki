<a name="Top"></a>
[\<< back to Mainpage](http://www.github.com/birlrobotics/birl_baxter/wiki/mainpage_en)

EN | 中文

#Demo 9 - Hybrid Position and Force Controller (unfinished)
***
***

>#####Navigation
1. <a href="#Summary">Summary</a>
2. <a href="#Video">Video</a>
3. <a href="#Quickstart">Quickstart</a>
4. <a href="#Structure">Structure</a>
5. <a href="#FAQ">FAQ</a>

<br /><br /><br />


<a name="Summary"></a>
###Summary
***
This work is divided into 3 steps.<br />
#####Step 1 : design a torque controller to control the velocity in joint space<br />
######step 1.1: control a joint at one time (the work where we are) <br />
First we trun off the gravity compensations. And we get the informations(actual velocities) we want from the topic /robot/limb/right/gravity_compensation_torques, and then use the PID algrithm to control it(S0 joint). <br />
Phenominon:<br />
The joint can move in desired speed but vibrate. This is because the actual velocity is not so accurate. So we may need to have a filter.
<br />
######step 1.2: control seven joints at one time<br />
#####Step 2 : design a torque controller to control the position in Cartesian space<br />
#####Step 3 : combine a torque controller to control the force in Cartesian space<br />


#####Files Location:
- ./demos/demos_sysu_baxter/src/HPFC
<br /><br /><br />


<a name="Video"></a>
###Video
***
Wait
<br /><br /><br />


<a name="Quickstart"></a>
###Quickstart
***
Beofore you run this node, please make sure your computer have been connected to the baxter. 

    $ ./mpid4
    
<br /><br /><br />


<a name="Structure"></a>
###Structure
***
<br /><br /><br />

<a name="FAQ"></a>
###FAQ
***