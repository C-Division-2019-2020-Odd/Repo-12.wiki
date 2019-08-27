# BOTTLE CAPPING MACHINE WITH AUTOMATION BY GROUP 12

## GROUP DESCRIPTION:

### MENTOR
[UNNATI MADAM](https://github.com/unnatikoppikar)

### MEMBERS
| SL.NO | NAME | CONTACT |
|--| --|--|
|1| [SIDDHANTH](https://github.com/01FE19BME062) | 7353870383|
|2| [ABHISHEK](https://github.com/abhishekarakeri) | 9482817295 |
|3| [PRATEEK](https://github.com/pratiknyaliwal)| 7022071968 |
|4| [VISHAL](https://github.com/Vishal-01) | 9483476430 |

![AUTOMATED BOTTLE CAPPING MACHINE](https://github.com/C-Division-2019-2020-Odd/Repo-12/blob/master/BM.jpg)




[AUTOMATED BOTTLE CAPPING MACHINE](https://www.google.com/url?sa=i&source=images&cd=&cad=rja&uact=8&ved=0ahUKEwiR8rOV253kAhVVjOYKHczXAz8QMwhDKAMwAw&url=https%3A%2F%2Fwww.sanfoundry.com%2Fplc-program-perform-bottles-capping-rotating-mechanism%2F&psig=AOvVaw0wNghOSPgfZa57NqTEUgiw&ust=1566811863282771&ictx=3&uact=3) (1)




### **BOTTLE CAPPING MACHINES ARE BROADLY CLASSIFIED INTO THREE GROUPS .THEY ARE** :-



 



1.[MANUAL BOTTLE CAPPING MACHINE](https://github.com/C-Division-2019-2020-Odd/Repo-12/blob/master/MBC.jpg) (2)




![MANUAL BOTTLE CAPPING MACHINE](https://github.com/C-Division-2019-2020-Odd/Repo-12/blob/master/MBC.jpg)


![ OLDEN BOTTLR CAPPING MACHINE](https://github.com/C-Division-2019-2020-Odd/Repo-12/blob/master/download.jpg)











[OLDEN BOTTLE CAPPING MACHINE](https://github.com/C-Division-2019-2020-Odd/Repo-12/blob/master/download.jpg)(3)







[VEDIO OF WORKING OF MANUAL BOTTLE CAPPING MACHINE](https://www.youtube.com/watch?v=0qy7PR8xrPQ)(4)





2.[SEMI AUTOMATED BOTTLE CAPPING MACHINE](https://github.com/C-Division-2019-2020-Odd/Repo-12/blob/master/SBC.jpg)  (5)








![SEMI AUTOMATED BOTTLE CAPPING MACHINE ](https://github.com/C-Division-2019-2020-Odd/Repo-12/blob/master/SBC.jpg)







![SEMI AUTOMATED BOTTLE CAPPER](https://github.com/C-Division-2019-2020-Odd/Repo-12/blob/master/K.jpg)











[SEMI AUTOMATED BOTTLE CAPPER](https://www.sanfoundry.com/wp-content/uploads/2016/09/plc-program-perform-bottles-capping-rotating-mechanism-01@2x.png)




[ VEDIO WORKING OF SEMI AUTOMATIC BOTTLE CAPPING MACHINE](https://www.youtube.com/watch?v=AzCgEb_xHNA)(7)








3.[FULLY AUTOMATED BOTTLE CAPPING MACHINE](https://github.com/C-Division-2019-2020-Odd/Repo-12/blob/master/ACM.jpg) (8)







![FULLY AUTOMATED BOTTLE CAPPING MACHINE](https://github.com/C-Division-2019-2020-Odd/Repo-12/blob/master/ACM.jpg)






[VEDIO OF FULLY AUTOMATED BOTTLE CAPPING MACHINE](https://www.youtube.com/watch?v=JdXzMI1PXcs)(9)





 



##### " ONE OF THE EXISTING SOLUTION FOR AUTOMATIC BOTTLE CAPPING IS BY USING [PLC](https://en.wikipedia.org/wiki/Programmable_logic_controller)(10)  PROGRMMED BOTTLE CAPPING MACHINE"

[PLC LANGUAGE TUTORIAL](https://www.youtube.com/watch?v=PLYosK87D8E)(11)

###### PLC Program to Perform Bottle’s Capping with Rotating Mechanism (5![PLC PROGRAMMED BOTTLE CAPPING MACHINE]

This is a PLC Program to Perform Bottle’s Capping with Rotating Mechanism.

##### Problem Description
Water bottles are moved on a conveyor for capping. Screw caps are screwed to close the opening end of the bottle using rotating mechanism. Implement this process in PLC using Ladder Diagram programming language.


##### Problem Diagram(12)
![PLC PROGRAMMED  AUTOMATED BOTTLE CAPPING MACHINE](https://github.com/C-Division-2019-2020-Odd/Repo-12/blob/master/plc-program-perform-bottles-capping-rotating-mechanism-01%402x.png)
























[VEDIO OF PLC PROGRAMMED FULLY AUTOMATED BOTTLE CAPPING MACHINE](https://www.youtube.com/watch?v=xaCPP0zj8jg)(13)
##### PROBLEM SOLUTION


* To sense the bottle, proximity sensor is used.
* Used a timer to stop the cylinder motor for 2secs to screw caps.
* Used one more timer to run the motor for 1sec to rotate the cylinder.
* Bit Shift register is also used to perform this operation.
* Count the number of steps capping machine is placed from the sensor and set bit position to operate capping machine accordingly.
* In this example as you can see, bottle is 7 steps away from the proximity switch, so if Bit register B3:0 is used, then capping machine should be operated when B3:0/0 is shifted to B3:0/6.
Two inputs are given to this Capping machine, electric supply to run motor and pneumatic supply to push machine down cap ram.






##### PLC PROGRAM

List of Inputs and Outputs




 * I:1/0	= Start						 (Input)
 * I:1/1	= Stop						 (Input)
 * I:1.2	= Proximity					 (Input)
 * O:2/0	= Master coil / Run				 (Output)
 * O:2/1	= Cylinder motor				 (Output)
*  O:2/2	= Electric supply to capping machine motor	 (Output)
 * O:2/3	= Pneumatic supply to cap ram			 (Output)
 * BSL	= Bit shift left instruction			 (Logical)
*  B3:0	= Bit shift Register				 (Register)
*  B3:0/6	= Bit to energize capping machine		 (Bit)
*  R6:0	= Control register				 (Register)
*  T4:0	= Timer to run cylinder motor			 (Timer)
*  T4:1	= Timer to stop cylinder motor timer for capping (Timer)
 * LIM	= Limit output to perform capping                (Compare)


##### [Ladder diagram to automate screw cap process](https://www.sanfoundry.com/wp-content/uploads/2016/09/plc-program-perform-bottles-capping-rotating-mechanism-02@2x.png) (14)






![LADDER DIAGRAM TO AUTOMATE SCREW CAP PROCESS](https://github.com/C-Division-2019-2020-Odd/Repo-12/blob/master/plc-program-perform-bottles-capping-rotating-mechanism-02%402x.png)




##### PROGRAM DESCRIPTION
* RUNG001, RUNG002 and RUNG003 are used to operate cylinder motor.
* Assuming it takes 1.6secs to screw cap a bottle, conveyor is stopped for 2secs and capping is done.
* When the system is started, cylinder driving motor with address O:2/1 runs for one 1sec and stops for 2secs. Timer is set to auto reset mode by giving XIO of T4:1/DN in series to it. T4:0 is used to de-energize cylinder driving motor coil with address O:2/1 after 1sec and T4:1 is used to energize the same coil after 2secs.
RUNG004, RUNG005 and RUNG006 are used to operate bit shift register BSL and Capping Machine with address O:2/2.
* Whenever proximity sensor with input I:1/2 detects bottle and O:2/1 is energized, I:1/2 sets B3:0/0 bit. This bit is shifted when again this coil is energized.
From proximity to capping machine, distance is 7 steps. Hence bit B3:0/6 of B3:0 register is used to operate capping machine.
* Capping machine motor is connected with output O:2/2 which is energized till the process is running. Hence, simply letting master coil run the capping machine motor.
* When Accumulator value is between 2 to 18, pneumatic supply is activated and screw capping is operated that is when cylinder motor is stopped for 2secs and timer is between 0.2-1.8secs.




##### RUNTIME TEST CASES
|Inputs	        |        Output	  |   Physical Elements|
|--|--|--|
|* I:1/2 = 1	|        B3:0/0 = 1  | Set first bit of bit register|
|* O:2/0 = 1	 |       O:2/1 = 1   | Start cylinder motor|
|* T4:0/DN = 1     |	O:2/1 = 1 |   Stop cylinder motor after 2secs|
|* T4:1/DN = 1	   |     O:2/1 = 1 |   Start cylinder motor again|
|* T4:0/DN = 0	  |      BSL/EN = 1 |  Shift bit to left|
|* O:2/0 = 1	|        O:2/2 = 1  |  Start capping machine motor|
|* T4:0.ACC = 2<Accum<16|O:2/3 = 1|Activate pneumatic supply topush down cap ram for capping|



### SOME OF THE PATENTED MACHINES:

* #### [ROTARY FILLING / CAPPING MACHINE](http://www.huntersbarpackaging.com/rotary-filler.aspx)(15)
      
   ##### Features


![rotary filler capping machine](https://github.com/C-Division-2019-2020-Odd/Repo-12/blob/master/rotary-filler.jpg)

**ROTARY FILLER/ CAPPING MACHINE**(16)

![zoom view of roary  filler / capper machine](https://github.com/C-Division-2019-2020-Odd/Repo-12/blob/master/rotary-filler-zoom.jpg)

[ZOOMED VIEW OF ROTARY FILLER / CAPPING MACHINE](http://www.huntersbarpackaging.com/images/products/rotary-filler-zoom.jpg)(17)













*  PLC controlled machine with electronically variable speed control
* Control panel in front of machine with display for error readings and fault analysis
* Modem linked to PLC for remote access via Telephone line for technical analysis
* Rigid stainless steel welded base with NO bearings exposed
* No mild steel cladding
* “Easy-to-access” grease manifold distribute grease to all rotating parts underneath machine
* One jacking handle for all jacking sections
* Filling bowl jack with ACME thread for better life span
* Capping head and cap unscrambler jack simultaneously from one jacking point
* Filling bowl with knuckled radius for hygienic purposes
* Pneumatic product level control in tank
* Low viscosity level filling
* High viscosity level filling. (SA Patent)
* Rotary Filling & Capping machine
* “Anti-splash” valve attachment to prevent spillage. (SA Patent)
* “Pick & Place” or “On the fly” capping available
* Motorized capping. (Optional)
* Horizontal or vertical cap unscrambler
* Vertical capping head with stainless steel welded chute. (SA Patent)
* Low level cap sensor, stops machine to reduce losses
* Spring loaded capping chucks with magnetic clutch, running on stainless steel bearings, with no wearing parts
* Rapid release star wheel attachment. (SA Patent)
* Change parts and outer guide secured with quick-change mechanism. (SA Patent)
* Automatic, three directional CIP system to speed up cleaning process, and improve hygiene. (International Patent Pending)
* Full safety guarding, with safety switches on doors and panels to shut down machine if opened while running. (Optional)
Different machine options:
 *  Base handling machine for HDPE bottles with change parts
 *  Base handling machine for PET bottles with change parts
 *  Neck handling machine for PET bottles
















* #### [HENRY S BREWINGTON  BOTTLE CAPPING MACHINE](https://patents.google.com/patent/US771413A/en)(18)
![ HENRY S BREWINGTON](https://github.com/C-Division-2019-2020-Odd/Repo-12/blob/master/US771413-drawings-page-1(1).png)(19)
* [INVENTOR :HENRY S BREWINGTON](https://patents.google.com/?inventor=Henry+S+Brewington)(19)

* Worldwide applications
1903  US
* Application US15980203A events 
1903-06-02
* Application filed by Nat Cork And Seal Company
1903-06-02
* Priority to US15980203A
1904-10-04
* Application granted
1904-10-04
* Publication of US771413A
1921-10-04
* Anticipated expiration
2019-08-25
* Application status is Expired - Lifetime
   


## BIBLIOGRAPHY:
* [(1),(13),(14)  https://www.sanfoundry.com/plc-program-perform-bottles-capping-rotating-mechanism/](https://www.sanfoundry.com/plc-program-perform-bottles-capping-rotating-mechanism/)
* [(2)https://github.com/C-Division-2019-2020-Odd/Repo-12/blob/master/MBC.jpg](https://github.com/C-Division-2019-2020-Odd/Repo-12/blob/master/MBC.jpg)
* [(3)https://github.com/C-Division-2019-2020-Odd/Repo-12/blob/master/download.jpg](https://github.com/C-Division-2019-2020-Odd/Repo-12/blob/master/download.jpg)
* [(5)https://github.com/C-Division-2019-2020-Odd/Repo-12/blob/master/SBC.jpg](https://github.com/C-Division-2019-2020-Odd/Repo-12/blob/master/SBC.jpg)
* [(15),(16) http://www.huntersbarpackaging.com/rotary-filler.aspx](http://www.huntersbarpackaging.com/rotary-filler.aspx)
[(19)https://patents.google.com/?inventor=Henry+S+Brewington](https://patents.google.com/?inventor=Henry+S+Brewington)
* [(18)https://patents.google.com/patent/US771413A/en](https://patents.google.com/patent/US771413A/en)
* [(17)http://www.huntersbarpackaging.com/rotary-filler.aspx](http://www.huntersbarpackaging.com/rotary-filler.aspx)
* [(13)https://www.youtube.com/watch?v=xaCPP0zj8jg](https://www.youtube.com/watch?v=xaCPP0zj8jg)
* [(11)https://www.youtube.com/watch?v=PLYosK87D8E](https://www.youtube.com/watch?v=PLYosK87D8E)
* [(10)https://en.wikipedia.org/wiki/Programmable_logic_controller](https://en.wikipedia.org/wiki/Programmable_logic_controller)
* [(9)https://www.youtube.com/watch?v=JdXzMI1PXcs](https://www.youtube.com/watch?v=JdXzMI1PXcs)
* [(7)https://www.youtube.com/watch?v=AzCgEb_xHNA](https://www.youtube.com/watch?v=AzCgEb_xHNA)
* [(4)https://www.youtube.com/watch?v=0qy7PR8xrPQ](https://www.youtube.com/watch?v=0qy7PR8xrPQ)
* [(12)https://www.sanfoundry.com/wp-content/uploads/2016/09/plc-program-perform-bottles-capping-rotating-mechanism-01@2x.png](https://www.sanfoundry.com/wp-content/uploads/2016/09/plc-program-perform-bottles-capping-rotating-mechanism-01@2x.png)
* [(6)https://www.sanfoundry.com/wp-content/uploads/2016/09/plc-program-perform-bottles-capping-rotating-mechanism-01@2x.png](https://www.sanfoundry.com/wp-content/uploads/2016/09/plc-program-perform-bottles-capping-rotating-mechanism-01@2x.png)







# MY PROJECT INSTUMENTS


|SL.NO|COMPONENTS USED|CATEGORY|MECHANISM / WORKING PRINCIPLE|LINKS|
|--|--|--|--|--|
|1|CONVEYER BELT|MECHANICAL|ROLLING MOTION AND NEWTONS THIRD LAW|[https://en.wikipedia.org/wiki/Newton%27s_laws_of_motion](https://en.wikipedia.org/wiki/Newton%27s_laws_of_motion)|
|2|DC MOTORS(3)|ELECTRIC| ELECTROMAGNETIC INDUCTION|https://en.wikipedia.org/wiki/Electromagnetic_induction|
|3|ROBOT WHEELS |MECHANICAL|ROLLING MOTION|[https://en.wikipedia.org/wiki/Rolling](https://en.wikipedia.org/wiki/Rolling)
|4|STAND WITH BOTTLE CAPPER|MECHANICAL/ELECRICAL/ELECTRONIC|CIRCULAR MOTION WITH UP AND DOWN MOTION|https://www.youtube.com/watch?v=JdXzMI1PXcs|
|5|PLC PROGRAMMED CHP AND LAPTOP CONTROL OR AUDINO BOARD WITH LAPTOP|ELECTRONIC|PROGRAMMING TO CONRTOL MACHINE|[https://www.youtube.com/watch?v=JdXzMI1PXcs](https://www.youtube.com/watch?v=JdXzMI1PXcs)|
|6|CIRCULAR DISC WITH KNOTCH FOR BOTTLE|MECHANICAL|HOLDING BOTTLE|[[https://en.wikipedia.org/wiki/Newton%27s_laws_of_motion](https://en.wikipedia.org/wiki/Newton%27s_laws_of_motion)|]([https://en.wikipedia.org/wiki/Newton%27s_laws_of_motion](https://en.wikipedia.org/wiki/Newton%27s_laws_of_motion)|)|

# COST REQUIRED FOR THIS PROJECT : ABOUT 4500 RUPEES