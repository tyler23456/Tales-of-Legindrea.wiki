## Video Demonstration of the Project
* [https://www.youtube.com/watch?v=h4Qsk6yn9y4&t=42s](https://www.youtube.com/watch?v=h4Qsk6yn9y4&t=42s)

## About The Game
* Tales of Legindrea is an action-adventure, scifi third-person shooter.  It follows a protagonist named Rowin on his first day at an exoplanetary base called the Harbingers.  You play the role of a station guard tasked with protecting important areas from enemy attacks during times of war.
* For this project, I wanted to design systems that are commonly used in professional third-person shooters.  For example, using a behavior/ decision tree system for AI decisions, branching dialogue, and when interacting with different objects.  The behavior tree system is similar to what one might see in Unreal Engine, complete with a graph editor.  All the nodes of a graph and all their connections are condensed into a single file in the projects folder, making project organization much easier.  This greatly reduced the need for extra scripts or scriptable object files.  When debugging, the graph can be used during gameplay to determine the state of each node at any given time.
* A behavior tree also allows non-programmers to better understand and collaborate with the systems that use it.
* The aiming system uses animation rigging to achieve perfect aim.
* The player system has a main "Head" class that uses many other system-wide classes, each with their own functionality and events to help simplify and modularize code.
* All equipment uses scriptable objects with references to any visual effects as needed.  Mission names and the various tasks for each mission also use scriptable objects.  Lastly, loaded content uses Addressables.
* The game also uses third party/ built in Unity libraries: Cinemachine; Map Magic 2; Polygon Scifi Space and Polygon Nature Pack by Synty Studios, floating animations by PolygonMaker, RPG Character Mechanim Animations by Explosive, RPG VFX Bundle by HOVL Studio, Damage and Hit Sound by J.Bob Sound, Skill Icon Pack by Rexard, Smooth Camera Shaker by First Gear Games, Pro Sound Collection by Game Master Audio and a few others.

* The following are Screenshots from the game.
![Tales of Legindrea ](https://github.com/tyler23456/Tales-of-Legindrea/blob/main/Screenshots/Screenshot6.png)
![Tales of Legindrea ](https://github.com/tyler23456/Tales-of-Legindrea/blob/main/Screenshots/Screenshot2.png)
![Tales of Legindrea ](https://github.com/tyler23456/Tales-of-Legindrea/blob/main/Screenshots/Screenshot8.png)
![Tales of Legindrea ](https://github.com/tyler23456/Tales-of-Legindrea/blob/main/Screenshots/Screenshot3.png)
![Tales of Legindrea ](https://github.com/tyler23456/Tales-of-Legindrea/blob/main/Screenshots/Screenshot4.png)
![Tales of Legindrea ](https://github.com/tyler23456/Tales-of-Legindrea/blob/main/Screenshots/Screenshot5.png)
![Tales of Legindrea ](https://github.com/tyler23456/Tales-of-Legindrea/blob/main/Screenshots/Screenshot7.png)