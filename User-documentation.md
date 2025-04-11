### Download the executable

* Go to the [release page](https://github.com/sarahDH615/CS690-FinalProject/releases) and download the latest one

* Download the executable (`LearningTrackerProject.zip`)

* Unzip it locally in the location of your choice

### Run the application

* Make sure [.NET](https://dotnet.microsoft.com/en-us/download/dotnet/8.0) is installed

* Navigate inside the directory you unzipped

* Run the following command in a terminal:

    `dotnet LearningTracker.dll`

### Usage

#### Start Menu

The start menu will show four options: Progress, Notes, Manage Learning, and EXIT. 

![Start menu](https://github.com/sarahDH615/CS690-FinalProject/blob/main/images/start-menu.png)

The EXIT option will exit the script.

#### Progress

![Choose progress](https://github.com/sarahDH615/CS690-FinalProject/blob/main/images/choose-progress-summary.png)

Only the Progress Summary option is implemented at the moment. If choosing one of the other options besides Progress Summary, BACK, or EXIT, the script will exit after printing the following message:

    `Accessing un-implemented method occurred. Exiting script.`

You will be prompted to choose View All, View Completed, or View To-Do. 

![Choose progress view](https://github.com/sarahDH615/CS690-FinalProject/blob/main/images/choose-progress-view.png)

If choosing View All, you will see all Skills, with their related Goals and Milestones, printed, each with their status. The latter two options print either only the Skills, Goals, and Milestones with Completed status, or only the Skills, Goals, and Milestones with To-Do status.

Once the summaries are displayed, you'll be asked if you want to view more summaries. If you say yes, you'll be returned to the View All, View Completed, or View To-Do menu. If you say no, you'll be brought back to the Start Menu.

![Sample summary](https://github.com/sarahDH615/CS690-FinalProject/blob/main/images/sample-summary.png)

#### Notes

Like with Progress Summary, only one option, Add, is implemented at the moment, and the console message about an un-implemented method will print if choosing one of the other options besides Add, BACK, or EXIT.

When you select Add, you'll be prompted to enter a note name, description, and body. 

![Sample note entry](https://github.com/sarahDH615/CS690-FinalProject/blob/main/images/sample-note-entry.png)

Once you do so, you'll be prompted to connect it to a learning.

If you choose a learning type besides a Skill, you'll be prompted to first enter the Skill (and Goal) that learning is under.

![Sample non-skill connected learning](https://github.com/sarahDH615/CS690-FinalProject/blob/main/images/sample-non-skill-conn-learning.png)

Once you've entered the connected learning information, you'll can either Add More, go BACK, or EXIT. 

#### Manage Learning

Selecting Manage Learning will bring up another menu, with the options: View, Add, Edit, Delete, BACK, and EXIT.

![Start menu](https://github.com/sarahDH615/CS690-FinalProject/blob/main/images/manage-learning-options.png)

Like with Notes, only Add, is implemented at present and the console message about an un-implemented method will print if choosing one of the other options besides Add, BACK, or EXIT.

![Add more notes](https://github.com/sarahDH615/CS690-FinalProject/blob/main/images/options-add-more-notes.png)

BACK will bring you back to the start menu.

EXIT will exit the script.

#### Add Learning

There are three levels of learning available in the project, going from largest to smallest: Skill, Goal, and Milestone.

![Start menu](https://github.com/sarahDH615/CS690-FinalProject/blob/main/images/add-learning-options.png)

Each Milestone belongs to a Goal, and each Goal belongs to a Skill.

Each type of learning has a name, description, and status.

Once you select the type of learning desired, you will have the opportunity to fill in those fields.

![Start menu](https://github.com/sarahDH615/CS690-FinalProject/blob/main/images/goal-entry.png)

If you selected a Goal or Milestone, you will then have to connect those learnings to a parent learning (ie, a Skill for a Goal; a Skill and a Goal for a Milestone).

![Start menu](https://github.com/sarahDH615/CS690-FinalProject/blob/main/images/relate-a-skill.png)

Once you've created a new learning, you can either add additional ones, or you can go back, or exit the script.

![Start menu](https://github.com/sarahDH615/CS690-FinalProject/blob/main/images/post-learning-options.png)
