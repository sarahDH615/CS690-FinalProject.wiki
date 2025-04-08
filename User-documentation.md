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

At present, only Manage Learning is implemented. If choosing one of the other options besides EXIT or Manage Learning, the script will exit after printing the following message:

    `Accessing un-implemented method occurred. Exiting script.`

The EXIT option will exit the script.

#### Manage Learning

Selecting Manage Learning will bring up another menu, with the options: View, Add, Edit, Delete, BACK, and EXIT.

![Start menu](https://github.com/sarahDH615/CS690-FinalProject/blob/main/images/manage-learning-options.png)

Only the Add option is implemented at the moment.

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
