## Overview

Seniority allows for the automated management of an activity-based role. User activity that meets certain set conditions is tracked through a point system. Some of the possible conditions include:

* message type (length, emojis, etc.)
* messages in specific channels
* activity over a period of time (this one is really just how you set up your point system)

A server-wide daily cap can also be set so that people do not "farm" points. To allow for role removal and addition, set a lower and upper point threshold respectively. The process can be automatic or manually called. 

User point activity can be viewed by those with administrative roles. Users can also be exempt from role addition/removal by adding them to the blacklist.

## Installation requirements
```shell script
sudo apt-get install libsqliteodbc
```