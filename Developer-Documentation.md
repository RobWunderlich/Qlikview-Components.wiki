# QlikView Components Developer Documentation
QVC is a collection of reusable script components for use by QlikView Developers. The primary purpose of QVC is to speed development and provide a consistent model for building QlikView projects.

## Design Objectives
The design objectives for Qvc are:
1. Provide a consistent, stable and documented API.
2. Should be able to allow contribution by multiple distributed developers.
3. Must be able to grow, that is add new components, without losing clarity and quality.
4. Allow for continuous improvement and exploitation of new QV features.
QVC is not meant to cover all scripting tasks and scenarios. QVC is targeted at the “middle range” of scripting tasks. 

![Design Target](https://raw.githubusercontent.com/wiki/RobWunderlich/Qlikview-Components/images/design-target.png)

At the bottom of the complexity stack are trivial simple tasks such as file loading. These tasks would not benefit enough from QVC to justify using library routines.  To support tasks at the high end would require increasing complexity in QVC, possibly diminishing its quality and maintainability. 
