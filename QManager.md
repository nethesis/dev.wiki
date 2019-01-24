## Table of Contents  
1. [QManager](#toc_1)  
1. [STEP 1 - Queue tab functionalities (one for each queues)](#toc_2) (to complete...)
1. [STEP 2 - Realtime tab functionalities](#toc_3) (to complete...)
1. [STEP 3 - Summary tab functionalities](#toc_4) (completed)
1. [Lost Call tab](#toc_5)  
1. [Dashboard tab](#toc_6)  
1. [Queue waiting list](#toc_7)
1. [Monitor of call on hold](#toc_8)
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
- [X] drag and drop a waiting call to an agent or by using a contextual menu
- [ ] change the order of waiting calls (drag & drop) by changing the priority of the call (from the second call: the first one remains unchanged)
- [x] chat with agents
- [x] spy & intrude in all agents calls

_Data to be showed_

- [x] for each agent:
    - name
    - extension id (main extension)
    - extension real-time status (green, red, ...)
    - extension status (dnd, call-forward with destination with icons). It corresponds to user presence. It has precedence on previous status: e.g. when dnd is enabled below color is not showed
    - list of the queues to which he belong
    - current call information:
        - counter part number
        - call direction
        - call duration
    - status color:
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
- [x] queue (actual queue summary - not real-time but from midnight to now):
    - number of entered calls
    - number of processed calls and percentage of
    - number of calls processed before service level (<60 of old queueman) and percentage of
    - number of failed calls and percentage of
    - number of failed calls for timeout, empty call, full call ….
    - number of invalid call and percentage of
    - min, max & average for waiting and connected calls (from midnight)


<a name="toc_3"/>

## Realtime tab functionalities

**Queue section**

- [x] Realize a set of counter with data about all queues:

1. total calls
1. waiting calls
1. connected calls
1. online agents
1. paused agents
1. offline agents
1. talking agents
1. free agents

- [x] Realize a bar chart for each queue with the total real-time data of:

1. total calls
1. waiting calls
1. connected calls

- [x] Realize a bar chart for each queue with the real-time data of:

1. online agents
1. paused agents
1. offline agents
1. talking agents
1. free agents

Note: each graphic reports data about a single queue.

**Agent section**

- [X] For each agent a graphic box must be showed each containing the following data for each belonging queue:

- status (login, logout, pause) for own queues
- extension status (registered, ringing, busy(in->caller number/name or out->called number/name) (conversation time), unregistered)
- datetime of last login
- datetime of last logout
- datetime of last started pause ( can be the current pause: in this case is yellow)
- duration of last pause ( can be the current pause: in this case is yellow)
- number of answered calls for own queues (A)
- time from last call for own queues (B)
- default sort agents by name ???


For each agent the user can do the following **actions:**
- [x] pause/unpause agent in all his queues
- [ ] pause/unpause agent in all his queues with a selection of multiple agents
- [x] login/logout agent in all his queues
- [ ] login/logout agent in all his queues with a selection of multiple agents

- [X] The user can **filter** the agents by:

- name
- extension

- [X] The user can **sort** the agents by:

- number of answered calls for own queues (A)
- time from last call for own queues (B)

<a name="toc_4"/>

## Summary tab functionalities

*Note: update every info every 2 minutes*

**Agent:**
- [x] status (extension & agents for each queue)
- [x] answered calls
- [x] outgoing calls
- [x] missed calls (all not answered calls, also if the call has been taken from another user)
- [x] calls length (min (from both in&out), max(from both in&out), average(from both in&out), total incoming, total outgoing)
- [x] last login, last logout
- [x] time from last call (in or out)
- [x] time at phone (total incoming + total outgoing)

For each queue:
- [x] logon: total time passed into the queues
- [x] pause time: total time passed in pause status in all the queues
- [x] pause/logon time (percentage of pause on logon)
- [x] employment (percentage of time at phone on logon)

**Queue the need is to have some graphics about the total data of:**
- [x] number of entered calls (of all queues) (pie chart: total of all queues and each section is a queue)

bar chart for each of the followings (try to group them if it is possible):
- [x] number of processed calls and percentage of
- [x] number of calls processed before service level and percentage of
- [x] number of failed calls and  percentage of
- [x] number of failed calls for timeout, empty call, full call …
- [x] number of invalid call and percentage of
- [x] waiting min, max, average, duration min, max average
 

<a name="toc_5"/>

## Lost Call tab

- List of lost call with date, queue, caller name and number ... like CTI module.
- No recall function but notification of lost call to an agent chosen from a list.
- The list shows the agents of the queue where the call has been lost.
- Check community requests and discuss...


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


## Queue Waiting list:

Queue waiting list to show in a big monitor


## Monitor of call on hold:

Add in realtime tab and summery tab how much an agent puts on hold his calls 
https://community.asterisk.org/t/detect-agent-on-call-or-on-hold-or-unreacheable/73042/7