## Summary

The application will have three top-level options when starting up: Progress, Notes, and Manage Learning. These correspond to the three use cases noted on the [Activity Diagrams](https://github.com/sarahDH615/CS690-FinalProject/wiki/Activity-Diagrams) page. Several sub-menus will re-use the same procedures, which are indicated in the [Common Procedures](#common-procedures) section below, and are referenced in the [Draft high-level implementation](#draft-high-level-implementation) section below using _italics_.

Refer to the [Prototype](https://github.com/sarahDH615/CS690-FinalProject/wiki/Prototype) page to see how this sequence of menus might play out in a graphical interface.


## Menus

### Starting menu
```
Choose activity, or EXIT to exit LearningTracker: [Selection Menu]
    Progress
    Notes
    Manage Learning
    EXIT
```
### Progress activity menus
```
Choose action, BACK to return to main menu, or EXIT to close app: [While Loop Selection Menu]
    Progress Summary 
        View All
        View Completed
        View To-Do
    Update Progress 
        Choose skill [Selection Menu]
        Choose goal [Selection Menu]
        Choose milestone [Selection Menu]
        Choose status [Selection Menu]
            Complete
            Reset To To-Do
    BACK
    EXIT
```

### Notes activity menus
```
Choose action, BACK to return to main menu, or EXIT to close app: [While Loop Selection Menu]
    View
        Choose note name [Selection Menu]
    Add
        Enter note name [Field]
        Enter note description [Field]
        Enter note body [Field]
        Choose skill [Selection Menu]
        Choose goal [Selection Menu]
        Choose milestone [Selection Menu]
    Edit
        Choose note name [Selection Menu]
        Edit note name [Field]
        Edit note description [Field]
        Edit note body [Field]
        Edit learning connections or Save [Selection Menu]
            Edit learning connections
                Choose skill [Selection Menu]
                Choose goal [Selection Menu]
                Choose milestone [Selection Menu]
            Save
    Delete
        Choose note name [Selection Menu]
        Delete [Selection Menu]
            Yes
            No
    BACK
    EXIT
```

### Manage Learning activity menus
```
Choose action, BACK to return to main menu, or EXIT to close app: [While Loop Selection Menu]
    View
        Choose skill [Selection Menu]
        Choose goal [Selection Menu]
        Choose milestone [Selection Menu]
    Add
        Choose learning [Selection Menu]
            Skill
            Goal
            Milestone
        Enter learning name [Field]
        Enter learning description [Field]
        Choose skill to save under [Selection Menu -- Optional: Depends on previous menu]
        Choose goal to save under [Selection Menu -- Optional: Depends on previous menu]
    Edit
        Choose skill [Selection Menu]
        Choose goal [Selection Menu]
        Choose milestone [Selection Menu]
        Edit learning name
        Edit learning description
        Edit learning connections or Save [Selection Menu -- Optional: Only for Goals and Milestones]
            Edit learning connections
                Choose new skill to associate with [Selection Menu]
                Choose new goal to associate with [Selection Menu -- Optional: Only for Milestones]
            Save
    Delete
        Choose skill [Selection Menu]
        Choose goal [Selection Menu]
        Choose milestone [Selection Menu]
    BACK
    EXIT
```

## Draft high-level implementation

* Outer while loop for start menu

    * Progress: while loop

        * Progress Summary

            * [_SkillGoalMilestoneChoose_](#skillgoalmilestonechoose) to locate specific learning

            * Retrieve the appropriate learnings from the data store, filtering by status if that has been requested

            * Display of the requested skill and any descendants
        
        * Update Progress

            * [_SkillGoalMilestoneChoose_](#skillgoalmilestonechoose) to locate specific learning
            
            * Based on status choice:

                * Update the status in the record and save back to data store

        * Back: returns to start menu while loop

        * Exit: exits the app entirely

    * Notes: while loop

        * View

            * Based on note name choice:
            
                * Note information is retrieved from the data store and displayed

        * Add

            * [_SkillGoalMilestoneChoose_](#skillgoalmilestonechoose) to locate specific learning
            
            * If [_ExistenceCheck_](#existencecheck) is passed/completed:

                * Note is either saved to the data store as a new entry or an existing entry is overwritten 

        * Edit

            * [_SkillGoalMilestoneChoose_](#skillgoalmilestonechoose) to locate specific learning
            
            * If [_ExistenceCheck_](#existencecheck) is passed/completed:

                * Updated note contents are saved back to the data store

        * Delete

            * Based on note name choice and delete confirmation:
            
                * Note is removed from the data store
        
        * Back: returns to start menu while loop

        * Exit: exits the app entirely

    * Manage learning: while loop

        * View

            * [_SkillGoalMilestoneChoose_](#skillgoalmilestonechoose) to locate specific learning
            
            * Based on choices about display filtering:
            
                * Learning is printed to the console with descendants if applicable

        * Add

            * _ChooseLearningLevel_ to discern correct learning level to store as
            
            * Conditional logic based on decisions made in [_ChooseLearningLevel_](#chooselearninglevel):

                * Using [_SaveLearningCommon_](#savelearningcommon) and additional storage of ancestor skill (if Goal or Milestone) and parent goal (if Milestone) to store values to variables:

                    * New learning is given an ID, the default status of 'To-Do', a name and description, and parent skill's (if Goal) ID or parent goal's (if Milestone) ID is saved to the record in the data store

        * Edit

            * [_SkillGoalMilestoneChoose_](#skillgoalmilestonechoose) to locate specific learning

            * If Goal or Milestone:

                * If Edit learning connections is chosen:

                    * If [_ExistenceCheck_](#existencecheck) is passed/completed:

                        * Parent and, if applicable, ancestor learning associations for the learning are updated
            
            * Updated learning contents are saved back to the data store

        * Delete

            * [_SkillGoalMilestoneChoose_](#skillgoalmilestonechoose) to locate specific learning
            
            * If delete confirmation:
            
                * Learning is removed from the data store

        * Back: returns to start menu while loop

        * Exit: exits the app entirely

    * Exit: exits the app entirely

## Common Procedures

### SkillGoalMilestoneChoose

``` 
Choose skill: skillName (this will narrow the options for goals)

Choose goal: goalName (can be empty to signify searching skills; this will narrow the milestones search)

Choose milestone: milestoneName (can be empty to signify searching goals)

Retrieval from the data store of the appropriate learning
```

### ChooseLearningLevel

```
Choose learning level: Skill, Goal, or Milestone

Determines additional options to apply in next steps
```

### ExistenceCheck

``` 
The IDs are retrieved from each learning level
If either a goal or milestone is not chosen, replaced with 00
Skill choice is mandatory
Data store is searched for a note with that ID and name combination

while there already exists a record with the ID and name combination:

    Choose: Update record name, Update skill-goal-milestone association, Overwrite existing record

        Update record name:

            user re-enters the record name

            ID and name check repeated

        Update skill-goal-milestone association:

            user returns to ‘choose skill, goal, milestone’ section and re-inputs those fields

            ID and name check repeated

        Overwrite existing record: while loop is broken out of
```

### SaveLearningCommon

```
Enter learning name

Enter learning description
```
