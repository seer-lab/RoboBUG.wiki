# RoboBUG
***

![](http://i.imgur.com/wSqaGnW.png)

**What is RoboBUG?**

RoboBUG is a game designed to teach debugging to novice programmers. The player takes the role of a scientist who is tasked with exterminating all of the bugs that have infected his robotic 'Mech Suit', using various techniques that reflect real debugging strategies. The player traverses code in his hunt for the bugs, and must use various tools such as a Breakpointer tool to set breakpoints or a Warper tool to jump from function to function.

RoboBUG was created by Michael Miljanovic under the supervision of Dr. Jeremy Bradbury, in the Software Quality Research Laboratory (SQRLab) at the University of Ontario Institute of Technology (UOIT).

All artwork and sounds used in the game are open sourced, licensed under a Creative Commons Attribution-ShareAlike3.0 Unported License.

***


**Controls**
* Arrow Keys - Movement
* Left Control - Throw Active Tool
* Tab - Change Active Tool


***

**Levels**

The RoboBUG game is composed of five different levels, each of which requires the player to use a different debugging technique.

* **Level 1 - Code Tracing**
  * A bug in the mech suit's movement system is preventing it from properly calculating external forces. The player must discover why the calculation is incorrect and catch the bug that is causing it.
* **Level 2 - (Black Box) Testing**
  * Without being able to view internal code, the player must discover the faults with three functions that calculate values used in the mech suit's laser. To do this, the player must come up with several test cases that will uncover conditions that cause the code to crash.
* **Level 3 - Print Statements**
  * As an introduction to getting feedback on program behaviour, the player must insert print statements into a threat-evaluation (sorting) function. After inserting print statements, the player must look at the output of the program to determine where the bug in the code is.
* **Level 4 - Divide-And-Conquer (with error message reports)**
  * The mech suit has a large color database that is too large to manually trace through. This level requires the player to comment out segments of code in order to isolate the bug. The mech suit has an error message reporter that tells the player whether or not they have commented out code that is causing a problem.
* **Level 5 - Breakpoints and Debuggers**
  * This final level uses a makeshift 'debugger' that allows the player to step through code and see its behaviour. By doing so, the player can determine why the mech suit is not correctly calculating the distance from itself to other objects. Using breakpoints to stop the code while it is running, the player can observe variable values and figure out what section of the code contains the last bug.

***

**Tools**

The player has access to five tools that are used in various different levels.


* **Bugcatcher**

    ![](http://i.imgur.com/kgRMKCK.png)
  * In most levels, the bugcatcher tool is used when the player has determined the location of the bug. Throwing the bugcatcher at a bug kills it and allows the player to proceed to the next level.

</br>

* **Tester** 

    ![](http://i.imgur.com/KXX2jdt.png)
  * The tester tool is used primarily in the second level, in order to run the test cases that the player has generated. It has an additional use in the fifth level where it runs the debugger on the code after the player has set at least one breakpoint.

</br>
* **Activator**

    ![](http://i.imgur.com/ZUwjUpS.png)
  * The activator is used to toggle certain aspects of a level. For example, in the third level it toggles print statements, and in the fourth level, it comments or uncomments out a piece of code.

</br>
* **Breakpointer** 

    ![](http://i.imgur.com/iwgZXQ4.png)
  * The breakpointer is used exclusively in the fifth level, where it is used to toggle breakpoints that are used in the debugger system.

</br>
* **Warper** 

    ![](http://i.imgur.com/U2YZT9k.png)
  * The warper allows the player to leap from function to function and examine different regions of code. For example, in the fourth level, it allows the player to observe the code that has been commented out and identified as the faulty region.

***


**Points**

Players are awarded points based on their efficiency at completing each level. Points are awarded at the end of a level based on how quickly the level was completed. Players lose points every time they throw a bugcatcher tool at a line of code that does not have a bug.