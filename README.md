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

Indítsunk el egy egyszerű launch fájlt, majd nézzük meg a tartalmát is:
```
--- go to tab t1 ---

[t1:1] $ ros2 launch turtlesim multisim.launch.py
[t1:2] $ nano /opt/ros/humble/share/turtlesim/launch/multisim.launch.py
```
Az alsó terminál nézetet osszuk ketté, és publikáljunk sebességet külön-külön a két szimulátornak:
```
--- split t1:2 horizontally ---

[t1:2] $ ros2 run turtlesim turtle_teleop_key --ros-args --remap /turtle1/cmd_vel:=/turtlesim1/turtle1/cmd_vel

[t1:3] $ ros2 topic pub  /turtlesim2/turtle1/cmd_vel geometry_msgs/msg/Twist "{linear: {x: 2.0, y: 0.0, z: 0.0}, angular: {x: 0.0, y: 0.0, z: -1.8}}"
```
Végül zárjuk be a terminálablakot.

## 3. Hasznos ROS komponensek és kiegészítők (Gazebo, RViz, TF)

Nyissunk egy új terminálablakot, osszuk ketté vízszintesen, és indítsunk el egy összetettebb alkalmazást: GoPiGo3 szimuláció

```
[t1:1] $ ros2 launch gopigo3_simulation gopigo3_simulation_launch.py
```
Nézzük meg a Gazebo kliensben megjelenő szimulált robotot és környezetet. 

Nyissunk új terminál tab-ot (t2) és nézzük meg ezeket:
```
[t2] $ ros2 node list
[t2] $ ros2 topic list
[t2] $ ros2 topic echo /scan
```

Hogyan lehetne jobban megfigyelni az ilyen összetett üzeneteket? Az első terminál tab-on a Gazebo alatt indítsuk el az RViz-t:
```
[t1:2] $ rviz2
```
Töltsük be az előre elkészített RViz config fájlt: `File > Open Config > gopigo3.rviz`

Vizsgáljuk meg a következőket RViz-ben:
- Robotmodell
- Lidar mérések

Terminál:
```
[t2] $ ros2 topic pub /cmd_vel geometry_msgs/msg/Twist "{linear: {x: 0.05, y: 0.0, z: 0.0}, angular: {x: 0.0, y: 0.0, z: 0.3}}"
```

rqt: Node graph
- Nodes: /gazebo, /joint_state_publisher, /robot_state_publisher, /rviz
- Topics: /robot_descrition, /joint_states, /scan, /cmd_vel

![](pic/rqt_config_3.png)

Újra RViz:
- TF: Keretek, transzformációk

Terminál:
```
[t2] $ ros2 run tf2_tools view_frames -o frames
[t2] $ evince frames.pdf
```


## 4. ROS Navigation

Nyissunk egy új terminálablakot, és osszuk ketté vízszintesen, a felsőt pedig függőlegesen.

```
[t1:1l] $ ros2 launch gopigo3_simulation gopigo3_simulation_launch.py
[t1:2]  $ ros2 launch gopigo3_navigation gopigo3_navigation_sim_launch.py
[t1:1r] $ rviz2 -d .rviz2/gopigo3_nav.rviz

--- new tab (t2) ---

[t2] $ ros2 node list
```
Fontosabb node-ok:
- gazebo
- gopigo3 controller
- lidar controller
- joint state publisher
- robot state publisher
- rviz
- bt navigator
- planner server (global planner)
- controller server (local planner)
- behavior server
- global costmap
- local costmap
- slam toolbox (simultaneous localization and mapping)

```
[t2] $ ros2 action list -t
[t2] $ ros2 action info /navigate_to_pose
[t2] $ ros2 interface show nav2_msgs/action/NavigateToPose
```

Opcionálisan megnézhetjük valós GoPiGo3 robottal is:
```
[t1:1] $ ssh ubuntu@ros2hh.local
[t1:1] $ ros2 launch gopigo3_bringup gopigo3_bringup_launch.py
[t1:2] $ ros2 launch gopigo3_ros2 gopigo3_ros2_real_launch.py
[t1:3] $ rviz2 -d .rviz2/gopigo3_nav.rviz
```


## 5. Esettanulmány: Robot pingpong


## Hasznos linkek

- OSRA: https://osralliance.org/
- ROS: https://www.ros.org/
- Documentation for Active ROS Distributions: http://docs.ros.org/
- History of ROS: https://www.theconstruct.ai/history-ros/
- Wikipedia: https://en.wikipedia.org/wiki/Robot_Operating_System
