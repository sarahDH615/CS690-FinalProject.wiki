### Tools Needed

* [.NET SDK 8](https://dotnet.microsoft.com/en-us/download/dotnet/8.0)

* [Git](https://git-scm.com/)

### Clone locally

* In your terminal of choice, navigate to the location to which you'd wish to clone the repo, and type: 

    `git clone https://github.com/sarahDH615/CS690-FinalProject.git`

### Testing

* To make sure your setup has been done correctly, navigate into the solution directory (`cd LearningTrackerProject`) within the locally cloned repo, and type:

    `dotnet test`

* If you see all the tests passing, your setup is correct

### Running the project in the cloned repo

* Go into the solution directory within the repo

* Go into the project directory

* Run the project

```
cd LearningTrackerProject
cd LearningTracker
dotnet run
```

### Running the project as an executable

Refer to the [Download the executable](https://github.com/sarahDH615/CS690-FinalProject/wiki/Deployment-Documentation#download-the-executable) and [Run the application](https://github.com/sarahDH615/CS690-FinalProject/wiki/Deployment-Documentation#run-the-application) on the [User documentation](https://github.com/sarahDH615/CS690-FinalProject/wiki/Deployment-Documentation) wiki page.

### Development

The main branch of this repository does not allow direct pushes. In order to contribute to this project:

* Create a branch

* Make changes

* Make sure to test your changes locally

* Commit and push your branch

* Open a pull request to the main branch

### Releases

In order to create a new release, follow these steps:

* Navigate to the solutions directory within the locally cloned repo, and run

    `dotnet publish`

* Navigate to the Release\net8.0 directory

    `cd LearningTrackerProject/LearningTracker/bin/Release/net8.0/`

* Move the database files (Skills.txt, Goals.txt, Milestones.txt, Notes.txt) into this directory if desired

* Zip the project file

    `zip -r LearningTrackerProject.zip *`

* Create a GitHub release with relevant version number and notes
