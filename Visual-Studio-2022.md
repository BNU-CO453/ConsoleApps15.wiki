# Short Guide to Visual Studio 2022
![VS 2022 17.01](https://github.com/BNU-CO453/ConsoleApps15/blob/master/ConsoleAppProject/Images/2022-01-23_20-39-07.png)

## Download Visual Studio 2022

For use at home you can download and install the Community edition of Visual Studio 2022 for free

[Downloading Visual Studio for Windows and Mac](https://visualstudio.microsoft.com/downloads/)   
  
If you are going to be working on a Mac then you will need to use SQlite, MySQL or follow the video below to install Docker in order to access Microsoft SQL Server in a Linux virtual environment.  This is only need for App03 and App04 both of which create a database

[How to use Microsoft SQL Server in Docker on a Mac](https://www.youtube.com/watch?v=qSbdjQOcd6Q&ab_channel=CompleteCloudGuru)

Alternatively you can go to [BucksAnywhere](https://bucksanywhere.bucks.ac.uk/login) and use Visual Studio 2019 Enterprise edition.  This does not install the software in the usual way.  It uses Microsoft's [System Centre Configuration Manager (SCCM) ](https://docs.microsoft.com/en-us/mem/configmgr/core/understand/introduction) which has been available since 2012 and requires the installation of an AppsAnywhere client.

## New Git Experience in Visual Studio 

As of version 16.8.3 Visual Studio is now the default experience and there is a Git menu in the main menu bar.

[This is summarised in this 5 minute video](https://youtu.be/UHrAg3iKoe0)    

[More details can be found in this Microsoft Documentation](https://docs.microsoft.com/en-us/visualstudio/ide/git-with-visual-studio?view=vs-2019)

## History of Visual Studio

[History of Microsoft Development Languages](https://youtu.be/wI3vJDQnBWI)
![Visual Studio History](https://github.com/BNU-CO453/ConsoleApps15/blob/master/ConsoleAppProject/Images/VS%20History.jpg)    

This is a short video (15 mins) produced in 2020 plotting the history of language development by Microsoft from the early days of BASIC (1975) to C# today (2021).
## Visual Studio Code
Visual Studio Code is a very different product, although the name is similar.  It is a lightweight version of Visual Studio and lacks many of the advanced features.  However it has proved very popular as a multiplatform tools for developing a wide range of languages, and its development over the last 10 years has been interesting.  It could be used for console App development or ASP.NET Core development, but it cannot handle multiple projects as their is no concept of a solution containing projects.  It is fundamentally based on folders containing files with Git built in.
[The Development of Visual Studio Code]()    

You can use Visual Studio Code instead of Visual Studio as it is much smaller and will run much quicker on low performance computers.  It does require the use of the command prompt though.
[How to use Visual Studio Code for C# Console Applications](https://docs.microsoft.com/en-us/dotnet/core/tutorials/with-visual-studio-code)
## Class Diagrams in Visual Studio
You must have selected **Class Designer** in the **Individual Components** tab in Visual Studio Installer.  If you have not, reload Visual Studio Installer and Modify the installation.  

Then watch the following video.
[How to Add a Class Diagram to Visual Studio](https://www.youtube.com/watch?v=A2cNizik1O0&feature=youtu.be&ab_channel=DerekPeacock)

![Class Designer](https://github.com/BNU-CO453/ConsoleApps15/blob/master/ConsoleAppProject/Images/VS%20Class%20Designer.jpg)

You can then created an empty Diagrams folder inside your project and right click on the folder and Add -> New Item -> Class Diagram

![Class Diagram](https://github.com/BNU-CO453/ConsoleApps15/blob/master/ConsoleAppProject/Images/VS%20Class%20Diagram.jpg)

## Visual Paradigm
This is the best tool available for all sorts of Software Engineering diagrams including UML, Business Analysis, Project Management, Agile & Scrum Development.  It is widely used by major software development firms and will enhance your CV and job prospects.

![Visual Paradigm](https://github.com/BNU-CO453/ConsoleApps15/blob/master/ConsoleAppProject/Images/Visual%20Paradigm.jpg)
## Failed to Launch Debug Adaptor
![Debug Adaptor](https://github.com/BNU-CO453/ConsoleApps15/blob/master/ConsoleAppProject/Images/Failed%20to%20launch%20debug%20adapter.jpg)

If this error occurs go to **Debug -> Options** and make sure that JavaScript Debugging is not selected as shown below

![JavaScript Debugging](https://github.com/BNU-CO453/ConsoleApps15/blob/master/ConsoleAppProject/Images/Debug%20Options.jpg)
## Moving Visual Studio Windows
[This video shows you how to move the various Visual Studio Windows into different positions](https://www.youtube.com/watch?v=MqNLwuOTt3E&ab_channel=SHILPASINGHAMETHI)
## BucksAnywhere
BucksAnywhere can be used currently with **Visual Paradigm 16.3** which is the current version of VP or **Visual Studio Enterprise Edition** which should be 16.8.3 or 16.8.4      
[BucksAnywhere Login Page](https://bucksanywhere.bucks.ac.uk/login)
