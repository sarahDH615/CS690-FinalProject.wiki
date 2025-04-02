* Choose activity while loop: 'Progress, Notes, or Manage Learning, or type EXIT to close app'

    * Progress:

        * Choose action while loop: 'Update or View, or type HOME to return to main menu, or EXIT to close app'

            * Update: 
            
                * Note: the below chunk of code in italics will be referred to several times in this design, in future called 'SkillGoalMilestoneChoose'
                
                * _Choose skill: skillName (this will narrow the options for goals)_

                * _Choose goal: goalName (can be empty to signify searching skills; this will narrow the milestones search)_

                * _Choose milestone: milestoneName (can be empty to signify searching goals)_
                        
                * _Retrieval from the data store of the appropriate learning_

                * Choose: Complete or Reset To To-Do

                * Update the status in the record and save back to data store

            * View:
                
                * Choose: View All, View Completed, View To-Do

                * Retrieval from the data store of the appropriate learnings, filtering by status if that has been requested

                * Display of the requested skill and any descendants

    * Notes:
        
        * Choose action while loop: 'View, Add, Edit, or Delete, or type HOME to return to main menu, or EXIT to close app'
                    
            * View:
                
                * Choose note name

                * Note information is retrieved from the data store and displayed

            * Add:
            
                * Enter note name: newNoteName

                * Enter note description: newNoteDescription

                * Enter note body: newNoteBody

                * _SkillGoalMilestoneChoose_

                * Note: the below code in italics will be referred to in future as 'ExistenceCheck':

                * _The IDs are retrieved from each learning level (replaced with 00 if either a goal or milestone is not chosen, but skill is mandatory) and the data store is searched for a note with that ID and name combination_

                * _Existence check while loop:_
                
                    * _while there already exists a record with the ID and name combination:_

                        * _Choose: Update record name, Update skill-goal-milestone association, Overwrite existing record_

                            * _Update record name:_

                                * _user re-enters the record name_

                                * _ID and name check repeated_

                            * _Update skill-goal-milestone association:_

                                * _user returns to ‘choose skill, goal, milestone’ section and re-inputs those fields_

                                * _ID and name check repeated_

                            * _Overwrite existing record: while loop is broken out of_

                * Click save

                * Note is either saved to the data store as a new entry or an existing entry is overwritten 

            * Edit:
        
                * Choose note name

                * Edit note name

                * Edit note description: newNoteDescription

                * Edit note body: newNoteBody

                * Choose: Edit learning connections or save

                    * Edit learning connections

                        * _SkillGoalMilestoneChoose_

                        * _ExistenceCheck_

                        * Click save

                    * Save

                * Updated note contents are saved back to the data store

            * Delete

                * Choose note name

                * Confirm delete

                * Note is removed from the data store

    * Manage Learning:

        * Choose action while loop: 'View, Add, Edit, or Delete, or type HOME to return to main menu, or EXIT to close app':

            * View

                * _SkillGoalMilestoneChoose_

                * Learning is printed to the console with descendants if applicable

            * Add

                * _SkillGoalMilestoneChoose_

                * Skill

                    * Note: below code is referred to as 'SaveLearningCommon'

                    * _Enter learning name_

                    * _Enter learning description_

                    * New skill is given an ID and the default status of 'To-Do' and saved to the data store

                * Goal

                    * _SaveLearningCommon_

                    * Choose skill to save under: ancestorSkill

                    * New goal is given an ID, the default status of 'To-Do', and ancestorSkill's ID is saved to the record in the data store along with the goal name and description

                * Milestone

                    * _SaveLearningCommon_

                    * Choose skill to save under: ancestorSkill (used to filter list of goals)

                    * Choose goal to save under: ancestorGoal

                    * New milestone is given an ID, the default status of 'To-Do', and ancestorGoal's ID is saved to the record in the data store along with the milestone name and description

            * Edit

                * _SkillGoalMilestoneChoose_

                * Edit learning name: newLearningName

                * Edit learning description: newLearningDescription

                * If goal or milestone:

                    * Choose: Edit learning connections or save

                        * Edit learning connections

                            * Goal:

                                * Choose new skill to associate goal with

                                * _ExistenceCheck_

                            * Milestone:

                                * Choose new goal to associate milestone with

                                * _ExistenceCheck_
                            
                            * Click save

                        * Save
                
                * Else (skill):

                    * Save

                * Updated learning contents are saved back to the data store

            * Delete

                * _SkillGoalMilestoneChoose_

                * Confirm delete

    * HOME: returns to outermost while loop

    * EXIT: exits outermost while loop