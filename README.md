# ROS bevezető gyakorlat vázlat 

## 1. A ROS története (röviden)

1.1. Mikor indult

1.2. Motiváció, célok, alapkoncepció

1.3. Verziók, disztribúciók 

## 2. ROS alapú szoftverrendszerek működése és használata 

### 2.1. Node-ok, ROS CLI, rqt 

```
[t1:1] $ ros2 run turtlesim turtlesim_node 

--- split terminal horizontally --- 

[t1:2] $ ros2 run turtlesim turtle_teleop_key 

--- new tab t2 --- 

[t2:1] $ ros2 node list 
[t2:1] $ ros2 node info /turtlesim 
```

### 2.2. Node-ok közötti kommunikációs lehetőségek

#### 2.2.1. Topic

```
[t2:1] $ ros2 topic list 

--- go to tab t1 --- 

[t1:3] $ rqt 
```

A **/teleop_turtle**  és a **/turtlesim** kommunikál a **/turtle1/cmd_vel** topic-on keresztül. 

Bekapcsolva a névterezést és megjelenítve a levél topic-okat láthatóvá válik a **/turtle1/pose** és a **/turtle1/color_sensor** topic is. 

![](pic/rqt_config_1.png)

```
--- go to tab t2 --- 

[t2:1] $ ros2 topic info /turtle1/cmd_vel 
[t2:1] $ ros2 topic list –t 
[t2:1] $ ros2 interface show geometry_msgs/msg/Twist 
[t2:1] $ ros2 topic pub /turtle1/cmd_vel geometry_msgs/msg/Twist "{linear: {x: 2.0, y: 0.0, z: 0.0}, angular: {x: 0.0, y: 0.0, z: 1.8}}" 

--- split tab t2 horizontally --- 

[t2:2] $ ros2 topic echo /turtle1/cmd_vel 
[t2:2] $ ros2 topic echo /turtle1/pose 
```

Az **rqt** ablakban bekapcsolva a Debug node-okat és Topic-okat, láthatóvá válnak a **CLI node-ok** és az **rqt_gui** node, amint feliratkoznak és publikálnak az eddig látott és a **/rosout** topic-okra.

![](pic/rqt_config_2.png)

```
[t2:2] $ ros2 topic hz /turtle1/pose 
[t2:2] $ ros2 topic bw /turtle1/pose 
```

#### 2.2.2. Service

```
[t2:2] $ ros2 service list 
[t2:2] $ ros2 service type /clear 
[t2:2] $ ros2 service call /clear std_srvs/srv/Empty 
[t2:2] $ ros2 service type /spawn 
[t2:2] $ ros2 service list -t 
[t2:2] $ ros2 interface show turtlesim/srv/Spawn 
[t2:2] $ ros2 service call /spawn turtlesim/srv/Spawn "{x: 5.0, y: 5.0, theta: 0.0, name: ''}"
```

Ha az **rqt** ablakot frissítjük, látható, hogy megjelentek az új teknős névterében (/turtle2) ugyanazok a topic-ok, mint a másik esetében. Azonban az új teknős nem mozog, mert senki sem publikál a  
**/turtle2/cmd_vel** topic-ra. Indítsunk el egy újabb publisher-t a parancssorból: 

```
--- split t2:1 vertically --- 

[t2:1r] $ ros2 topic pub /turtle2/cmd_vel geometry_msgs/msg/Twist "{linear: {x: -1.0, y: 0.0, z: 0.0}, angular: {x: 0.0, y: 0.0, z: 0.6}}" 
```

Végül zárjuk be a felső két terminált (t2:1l és t2:1r), majd tüntessük el a második teknőst: 

```
[t2] $ ros2 service call /kill turtlesim/srv/Kill "name: 'turtle2'" 
```

#### 2.2.3. Action

A /turtlesim_node és a /turtle_teleop_key ablakában (t1 tab) vizsgáljuk meg a G|B|V|C|D|E|R|T billentyűk hatását (/turtlesim_node termináljában):

- Action goal elérése 
- Action goal felhasználó által megszakítva (cancel) 
- Action goal elvetése az action server által, amikor új goal érkezik (abort)

Menjünk vissza a terminálablak másik tab-jára (t2), és vizsgáljuk meg közelebbről az action tulajdonságait és működését: 

```
--- go back to tab t2 --- 

[t2] $ ros2 node info /turtlesim 
[t2] $ ros2 node info /teleop_turtle 
[t2] $ ros2 action list 
[t2] $ ros2 action info /turtle1/rotate_absolute 
[t2] $ ros2 action list –t 
[t2] $ ros2 interface show turtlesim/action/RotateAbsolute 

[t2] $ ros2 action send_goal /turtle1/rotate_absolute turtlesim/action/RotateAbsolute "{theta: 1.57}" 

[t2] $ ros2 action send_goal /turtle1/rotate_absolute turtlesim/action/RotateAbsolute "{theta: -1.57}" --feedback
```

### 2.3. Parameters

```
[t2] $ ros2 param list 
[t2] $ ros2 param get /turtlesim background_b 
[t2] $ ros2 param set /turtlesim background_b 100 
[t2] $ ros2 param dump /turtlesim 
```

### 2.4. Roslaunch


## 3. ROS alapú szoftverrendszerek fejlesztése 

### 3.1. Workspace, package
### 3.2. Build eszköz: colcon (CMake alapú)
### 3.3. Egy package felépítése: package.xml, CMakelists.txt
### 3.4. ROS Client Library 


## Hasznos linkek

- OSRA: https://osralliance.org/
- ROS: https://www.ros.org/
- Documentation for Active ROS Distributions: http://docs.ros.org/
- History of ROS: https://www.theconstruct.ai/history-ros/
- Wikipedia: https://en.wikipedia.org/wiki/Robot_Operating_System
