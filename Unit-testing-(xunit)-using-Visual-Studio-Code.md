Unit testing (xunit) using Visual Studio code
Link to YouTube video


1. Using the in-built Visual Studio Code (VSC) terminal, run `dotnet new console` to create a new console app.
2. Go to the extensions tab and install the following:
    - nuget package manager
    - C#
3. In VSC, type `command+shift+P` to open menu. Find `NuGet Package Manager: Add Package` and use it to install the following:
    - Microsoft.NET.Test.Sdk
    - xunit
    - xunit.runner.visualstudio


![](https://paper-attachments.dropbox.com/s_78C3121CCE60D94C7BBE8BE0949C95D7FA50B08E462818FAEDC45A2ACE9B85F5_1565080523355_image.png)

    

Note: These are automatically added to the project file (.csproj extension)

If we now run `dotnet build`, we get an error as there are now two entry points to start the program (the Main class & the test runner). 

To solve this, we add the line `<GenerateProgramFile>false</GenerateProgramFile>` to the project file. The dotnet build should now run successfully.


![](https://paper-attachments.dropbox.com/s_78C3121CCE60D94C7BBE8BE0949C95D7FA50B08E462818FAEDC45A2ACE9B85F5_1565080339136_image.png)

4. Add a test class - create a new file testclass.cs in the root of the project.
![](https://paper-attachments.dropbox.com/s_78C3121CCE60D94C7BBE8BE0949C95D7FA50B08E462818FAEDC45A2ACE9B85F5_1565080478127_image.png)


Define a test as above.

There are two types of tests:

    - [Fact] tests that are always true (conditions don’t vary)
    - [Theory] tests which are only true for a particular set of data
        - An example of this might be a test for a function that checks if a number is even. The test can be true or false, depending on the input
