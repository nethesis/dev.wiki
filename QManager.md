## Table of Contents  
1. [QManager](#toc_1)  
1. ~[STEP 1 - Queue tab functionalities (one for each queues)](#toc_2)~
1. [STEP 2 - Realtime tab functionalities](#toc_3)  
1. [Summary tab functionalities](#toc_4)  
1. [Lost Call tab](#toc_5)  
1. [Dashboard tab](#toc_6)  

--- 



<a name="toc_1"/>

# QManager

QManager (QM) will be present into NethCTI as a **new tab** next to “operators”,”phonebook”, ...
All the concepts of old “queueman” application remain valid for the new one.
From the settings page of cti, user can choose the queues to be displayed among those allowed by the administrator from the wizard.

The QM must be enabled per user by the admin using the specific permission inside profiles called “QManager”. Enabling it, a list of all queues is showed and the admin selectively enable each of them.

The QM shows the data about **ONLY the current day.**


<a name="toc_2"/>

## STEP 1 - Queue tab functionalities (one for each queues)

- show a tab for each queue
- showed agents are only those that belong to the queue

_Actions_

- [x] login/logout any agent in/from all their queues
- [ ] login/logout any agent in/from all their queues with a selection of multiple agents
- [x] paused/resume a single agent
- [ ] drag and drop a waiting call to an agent or by using a contextual menu
- [ ] change the order of waiting calls (drag & drop) by changing the priority of the call (from the second call: the first one remains unchanged)
- [x] chat with agents
- [x] spy & intrude in all agents calls

_Data to be showed_

- for each agent:
    - [x] name
    - [x] extension id (main extension)
    - [x] extension real-time status (green, red, ...)
    - [x] extension status (dnd, call-forward with destination with icons). It corresponds to user presence. It has precedence on previous status: e.g. when dnd is enabled below color is not showed
    - [ ] list of the queues to which he belong (seb)
    - [x] current call information:
        - counter part number
        - call direction
        - call duration
    - [x] status color:
        - green (agent is logged in into the queue and is free)
        - gray (agent is logged-out from the queue)
        - orange (call taken from another queue)
        - blue (call taken from current queue)
        - red (call not belonging to any queue)
        - yellow (the agent is in pause status)
- [x] show realtime queue status:
    - numbers of calls
    - waiting calls
    - connected calls
    - online agents
    - paused agents
    - offline agents
    - connected agents
    - free agents
    - busy agents for calls not in the queue
- queue (actual queue summary - not real-time but from midnight to now):
    - [x] number of entered calls
    - [x] number of processed calls and percentage of
    - [x] number of calls processed before service level (<60 of old queueman) and percentage of
    - [x] number of failed calls and percentage of
    - [x] number of failed calls for timeout, empty call, full call ….
    - [x] number of invalid call and percentage of
    - [ ] min, max & average for waiting and connected calls (from midnight)


<a name="toc_3"/>

## Realtime tab functionalities

**Queue: the need is to have some graphics about the total data of**
- total calls
- waiting calls
- connected calls
- online agents
- paused agents
- offline agents
- talking agents
- free agents

Each graphic reports data about all queues.

**Agent:**
- status (login, logout, pause) for own queues
- datetime of last login
- datetime of last logout
- datetime of last started pause ( can be the current pause: in this case is yellow)
- duration of last pause ( can be the current pause: in this case is yellow)
- extension status (registered, ringing, busy(in->caller number/name or out->called number/name) (conversation time), unregistered)
- number of answered calls for own queues (A)
- time from last call for own queues (B)
- sort agents by name

Actions:
- pause/unpause agent in all his queues also with a selection of multiple agents
- login/logout agent in all his queues also with a selection of multiple agents

Filter methods for agents:
- by "status login" (from oldest)
- by "status logout" (from oldest)
- by "status pause" (from oldest)
- by name, extension

Sort methods for agents:
- number of answered calls for own queues (A)
- time from last call for own queues (B)

<a name="toc_4"/>

## Summary tab functionalities

**Agent:**
- status
- answered calls
- outgoing calls
- missed calls
- calls length (min, max, average, total)
- last login, last logout
- time from last call (in or out)
- time at phone
- logon
- pause time
- pause/logon time
- employment

**Queue the need is to have some graphics about the total data of:**
- number of entered calls
- number of processed calls and percentage of
- number of calls processed before service level and percentage of
- number of failed calls and  percentage of
- number of failed calls for timeout, empty call, full call …
- number of invalid call and percentage of, waiting min, max, average, duration min, max average
 

<a name="toc_5"/>

## Lost Call tab

- List of lost call with date, queue, caller name and number ... like CTI module.
- No recall function but notification of lost call to an agent chosen from a list.
- The list shows the agents of the queue where the call has been lost.


<a name="toc_6"/>

## Dashboard tab:

The scope of the dashboard tab is to have a place to see all the current **alarms**.
The alarms can be:
  
- warning for too many calls waiting in a queue
- warning for too many busy agents
- warning for waiting times too high

A popup must notify an alarm.

The dashboard has also some "commercial" data:

- graphs to show call center data (call distribution, call outcome, agent distribution)
- top 10 agents with high employment
- ...
