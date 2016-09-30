# MicroRolls





















**Rana Al-Kadasi, 115187**

**Alexander Bondarenko, 116550**



**Introduction**

In our work, we focused on developing a simple application that allowed a user&#39;s interaction with a content displayed on the mobile phone&#39;s screen. This implementation is based on the research paper by Anne Roudaut et al. (2009) &quot;MicroRolls: Expanding Touch-Screen Input Vocabulary by Distinguishing Rolls vs. Slides of the Thumb&quot; and aimed to extend the existing gesture vocabulary that according to [1] is &quot;dramatically limited&quot;. The analysis of the common gesture&#39;s vocabulary that is implemented in modern smartphones is limited to that represented in Figure 1.

![](https://cloud.githubusercontent.com/assets/11993736/18996881/68a984f4-8732-11e6-99f9-ad18a7c7e101.png)
 
**Figure 1. Common Touch Gestures.**

The new category of gestures introduced in [1] and implemented in our project is called, according to [1] MicroRolls. This is an extension to a standard or common touch gestures vocabulary is shown in Figure 2.

![](https://cloud.githubusercontent.com/assets/11993736/18996884/6b43e218-8732-11e6-97e7-78f2536eb8f3.png)
 
**Figure 2. MicroRolls used in the study [1].**

Anne Roudaut et al. shows in [1] that combining four categories of thumb gestures, Drags, Swipes, Rubbings and MicroRolls, with other classification dimensions, can extend the gestures&#39; vocabulary on at least 16 elemental gestures that can be automatically recognized.

**Gestures Recognition**

Anne Roudaut et al. assumes in [1] that the user&#39;s fingertip &quot;has a spheroid shape&quot;. That creates a sort of &quot;ball on a flat screen&quot;[1]. Then the motion of the ball on the screen should be recognized either as sliding or rolling. &quot;The fingertip must have just the same two possible regimes of motion on a touchscreen. Finger motion being detected on the touch-screen, if the skin moves relative to the screen surface, then the fingertip is sliding, otherwise it is rolling.&quot; [1].

The experiment on tracking the user&#39;s finger movement conducted and described in [1] resulted in the kinematic traces for the 16-gesture extended vocabulary. This is presented in Figure 3.

![](https://cloud.githubusercontent.com/assets/11993736/18996885/6d2e5f5e-8732-11e6-8de7-6124e8e310ed.jpg)
 
**Figure 3. Instances of the kinematic traces produced on the touch-screen by the 16 elemental gestures.**

Finally, the new gestures&#39; vocabulary was designed and introduced in [1] that is fallen in 2 main categories:

• Six MicroRoll gestures: four straight gestures (in all cardinal directions) and two circular gestures (clockwise and counterclockwise);

• Ten Slide gestures: four Drag and four Swipe gestures (in all cardinal directions) plus two diagonal Rubbing gestures, small repetitive diagonal motions.

These 16 gestures are shown in Figure 4.

 ![](https://cloud.githubusercontent.com/assets/11993736/18996888/6fa0d442-8732-11e6-980d-62cd80757fbc.jpg)

**Figure 4. The 16 elemental gestures**

The most challenging part of the study described in [1] was to design and implement the recognition algorithm. The authors used quite sophisticated and effective machine learning algorithms &quot;supervised-learning algorithm based on K-nearest neighbors, in which the gestures are characterized by a set of 10 features from Rubine&#39;s algorithm.&quot;[1].

**Our Work and Implementation**

Being restricted in time and taking into consideration the project prerequisites, we focused on implementation of the 6 MicroRoll gestures for user&#39;s communication with the content presented on the smartphone&#39;s touchscreen. These are 4 MicroRolls in 4 cardinal direction as well as 1 clockwise circular and dragging in any direction on the touchscreen.

First, we started with implementation of the 4 MicroRolls in 4 cardinal directions. The user&#39;s study showed that movement of the fingertip on the screen due to limitation of the rolling of the &quot;ball&quot; shape of the finger could not be strictly done in horizontal or vertical directions. That set up a challenge for us to design an algorithm that was able to recognize intermediate directions that we grouped in 4 main categories (shown in Figure 5.):

1. UP includes up, up-right, up-left.
2. DOWN includes down, down-right, down-left.
3. LEFT includes left, left-up, left-down.
4. RIGHT includes right, right-up, right-down.

Once the gesture is recognized any action to the content on the screen can be applied. In our case, we implemented zoom-in, zoom-out, rotation of the image clockwise and counter-clockwise.

![](https://cloud.githubusercontent.com/assets/11993736/18996902/7e3b0630-8732-11e6-8123-354f0dbf2fad.jpg)
 
**Figure 5. MciroRoll Directions and Sub-directions.**

The structure of the designed and implemented algorithm in our project to recognize gestures is shown in Flowchart 1. The core idea of the algorithm is to track and calculate the distance between the point on the touchscreen when the first touch occurs and the point when the finger stops moving. Analyzing the distance afterwards, the algorithm makes a decision either it is dragging or MicroRoll.

Then the algorithm analyzes a geometry of the movement trace and makes a decision about direction of the MicroRolls. The core idea that the movement is identified as a MicroRoll if and only if the traces movement on the touchscreen is relatively small. For that reason the values for distance and d were defined empirically throughout a series of the experiments.

![](https://cloud.githubusercontent.com/assets/11993736/18996915/8b7e3c86-8732-11e6-83d3-fa8f6e54cb1b.png)





 
**Flowchart 1. Algorithm for gesture recognition**

**Issues and Difference from the Approach in the Paper**

The authors in [1] used to implement the gestures recognition algorithm quite complex machine learning approaches such as K-nearest neighbors and Rubine&#39;s algorithm. However, we designed a simple approach based on calculating distances as well as analysis of the coordinates&#39; changes to identify directions of the movement. This idea allowed us to successfully recognize cardinal directions; however, it was week in recognizing circular movement. To deal with this issue, we made research to study already existing methods.  Consequently, this led us to the second version of the implementation.

**Second Version of the Implementation.**

The approach [2] sees a movement track on the screen as a range of the adjacent lines having small length. This short lines has an inclination angle to one another. This is shown in Figure 6.

![](https://cloud.githubusercontent.com/assets/11993736/18996903/821b9f1c-8732-11e6-87b0-8eca5bee596e.png)
 
**Figure 6. Representing Movement Track as a Collection of Lines.**

The algorithm identifies a track as a straight line if the following inequality holds.

![](https://cloud.githubusercontent.com/assets/11993736/18996910/87589ce6-8732-11e6-9db9-92a322819917.png)
  
The angular difference can be calculated through a series of line segments. If the recognition of all the angle differences is more than 360 degrees, or even less than -360 this can be recognized as the circular movement clockwise or counter-clockwise respectively. Taking into consideration that the real circle &quot;drawn&quot; by the user on the touchscreen can be not closed, in the actual code samples greater than 320 degrees are applied for circular movement detection.

**Conclusion**

Working on the project, we realized that on the one hand design and implementation of the new gestures vocabulary could be applied in real mobile applications to provide the users with new solutions to manipulate the content on the smartphone display; on the other hand how challenging the task to recognize new vocabulary, specifically, MicroRolls is.

**References**

1. Roudaut, A., Lecolinet, E., Guiard, Y. MicroRolls: Expanding Touch-Screen Input Vocabulary by Distinguishing Rolls vs. Slides of the Thumb. CHI 2009 ~ Techniques for Mobile Interaction (Apr. 2009).

2. Touch gesture pattern recognition (http://samarian.tistory.com/entry/%ED%84%B0%EC%B9%98-%EC%A0%9C%EC%8A%A4%EC%B2%98-%ED%8C%A8%ED%84%B4-%EC%9D%B8%EC%8B%9D-%EB%AA%A8%EB%93%88) Accessed: 2016-15-09.