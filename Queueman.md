# Queueman

QueueMan (QM) will be present into NethCTI as a **new tab** next to “operators”,”phonebook”, ...
All the concepts of old “queueman” application remain valid for the new one.
From the settings page of cti, user can choose the queues to be displayed among those allowed by the administrator from the wizard.

The QM must be enabled per user by the admin using the specific permission inside profiles called “QueueMan”. Enabling it, a list of all queues is showed and the admin selectively enable each of them.

The QM shows the data about **ONLY the current day.**


## Queue tab functionalities (one for each queues)

- login/logout any agent in/from all their queues also with a selection of multiple agents
- paused/resume a single agent
- drag and drop a waiting call to an agent or by using a contextual menu
- change the order of waiting calls (drag & drop) by changing the priority of the call
- chat with agents
- spy & intrude in all agents calls
- show realtime queue status:
    - numbers of calls
    - waiting calls
    - connected calls
    - online agents
    - paused agents
    - offline agents
    - connected agents
    - free agents
    - busy agents for calls not in the queue
- queue (actual queue summary):
    - number of entered calls
    - number of processed calls and percentage of
    - number of calls processed before service level and percentage of
    - number of failed calls and percentage of
    - number of failed calls for timeout, empty call, full call ….
    - number of invalid call and percentage of
    - waiting min max
    - average
    - duration min
    - max average



### Show realtime queue status:

- numbers of calls
- waiting calls
- connected calls
- online agents
- paused agents
- offline agents
- connected agents
- free agents
- busy agents for calls not in the queue

### Queue (Actual queues summary):

- number of entered calls
- number of processed calls and percentage of
- number of calls processed before service level and percentage of
- number of failed calls and percentage of
- number of failed calls for timeout, empty call, full call ….
- number of invalid call and percentage of
- waiting min max
- average
- duration min
- max average


## Realtime tab functionality.

### Queue: the need is to have some graphics about the total data of
- Total calls
- Waiting calls
- Connected calls
- Online agents
- Paused agents
- Offline agents
- Talking agents
- Free agents

Each graphic reports data about all queues.

### Agent:
- Status (login,logout, pause) for own queues 
- extension status (registered, ringing, busy, unregistered)
- time from last call for own queues 
- Pause (time start) for own queues, agent in all his queues also with a selection of multiple agents
- answered calls for own queues 
- login/logout agent in all his queues also with a selection of multiple agents


## Summary tab functionality:

- agent 
- status, 
- answered calls, 
- missed calls, 
- calls length (min, max, average, total), 
- last login, last logout, 
- time from last call, 
- logon, 
- pause time, 
- pause/logon time, 
- employment.

## Queue the need is to have some graphics about the total data of:
- number of entered calls, 
- number of processed calls and percentage of, 
- number of calls processed before service level and percentage of, 
- number of failed calls and  percentage of, 
- number of failed calls for timeout, empty call, full call ….,
- number of invalid call and percentage of, waiting min, max, average, duration min, max average. 


## Lost Call tab
- List of lost call with date, queue, caller name and number …. like CTI module
- No recall function but notification of lost call to an agent chosen from a list.
- The list shows the agents of the queue where the call has been lost.



## Dashboard tab:

The scope of the dashboard tab is:
To have a place to see all the current alarms.
The alarms are  
- warning for too many calls waiting in a queue
- warning for too many busy agents
- warning for waiting times too high

A popup must notify an alarm.

The dashboard has also some “commercial” data:
- graphs to show call center data (call distribution, call outcome, agent distribution)
- top 10 agents with high employment
- ………
