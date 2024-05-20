## VGA Display
The location of the user is shown to the user via the VGA Monitor (M5 Core2) which receives location data through MQTT from the GUI.

<img src="https://github.com/RobMacH/Saturn-Black/blob/main/wiki_images/VGA_1.JPG" alt="VGA_1" width="400"/>
<img src="https://github.com/RobMacH/Saturn-Black/blob/main/wiki_images/VGA_2.JPG" alt="VGA_2" width="400"/>

## GP South Map
Each frequency spectrum vector in the training data will be classified to a specific location in GP South. These map to classes (numbers) in the dataset, the mapping is as follows:

### Level 2
<img src="https://github.com/RobMacH/Saturn-Black/blob/main/wiki_images/GPS_L2_Map.png" alt="L2_MAP" width="600"/>

0 - L2 West Dead End\
1 - L2 Stairwell West\
2 - L2 Common Area West\
3 - L2 Common Area North\
4 - L2 Common Area East\
5 - L2 Entry West\
6 - L2 Entry East\
7 - L2 Elevators\
8 - L2 Corridor West\
9 - L2 Corridor Centre\
10 - L2 Corridor East

### Level 1
<img src="https://github.com/RobMacH/Saturn-Black/blob/main/wiki_images/GPS_L1_Map.png" alt="L1_MAP" width="600"/>

11 - L2 Stairwell East\
12 - L1 West Dead End\
13 - L1 Stairwell West\
14 - L1 Entry Lower\
15 - L1 Entry Upper\
16 - L1 Elevator\
17 - L1 Corridor West\
18 - L1 Corridor Centre\
19 - L1 Stairwell East\
20 - L1 Hallway East