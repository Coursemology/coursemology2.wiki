# EXP and Levels
A key element of Coursemology's gamification feature is its Experience Points (abbreviated as 'EXP Points', or simply 'EXP') system. Users gain EXP by completing assignments, surveys etc. Gain enough EXP and you will level up! Your level determines your position on the leaderboard. Stay ahead of the game!


## TL;DR
This section describes how to implement a module that awards EXP.


## EXP Model

There are various components of Coursemology that may award EXP to users. Some possible Modules include:

- Assessments -- EXP awarded upon completion of Missions and Trainings
- Surveys -- EXP awarded upon completion of Survey
- LessonPlan -- Students are awarded EXP for attending class
- Forum -- Students are awarded EXP actively participating in forum discussions
- Manual EXP (see below)

### Design Decisions

#### Bonus EXP

To encourage student to complete assignments and tasks in a timely manner, some modules should be able to award "bonus EXP". For example, missions, training and surveys. The final decision was to have EXP Sources and Records each have two columns to record EXP -- one for regular EXP and one for bonus EXP. 

A proposed alternative was to have regular and bonus EXP as separate EXP Records. This design anticipates the possible situation where there might be more than two components to the total EXP and eschews the unnecessary field for EXP-awarding modules that do not award bonus EXP. However, it was abandoned because the resulting architecture would be overly complicated for the foreseeable use cases. The chosen design is easy to understand and consequently easy to modify should the need to accommodate more EXP components arise.

**Bonus Cut-off Date/Time**.

#### Manually Awarded EXP

## Level Model