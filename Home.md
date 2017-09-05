# Welcome to the Xanadu wiki!
Xanadu is an experimental game engine using OpenGL and boost.  It is currently designed for use in windows, a future port to other platforms may be considered.

## Status
Currently under initial development (not functioning)

## Overview

1. GlApp
The main application class.  This class must be subclassed to build an application.  It controls the startup and shutdown process and dispatches messages to all XIndividuals and XComponents in the system.  Finally it calls the update and render methods which render the frame.  

2. XThing
This is the base class of all game level objects in the system.  It is an abstract class that cannot be instantiated and supplies all subclass instances with a GUID.  XThing have no existence within the game system they simply allow and abstract way for certain game systems to handle to the objects in the system.  Only capabilities needed by all game objects will be added to this class in the future.

3. XIndividual
An individual is a class that can be instantiated and adds to the class hierarchy the notion of location, rotation, and scale.  These values are housed in a Transform that specifies the basic state of an object in the system. 