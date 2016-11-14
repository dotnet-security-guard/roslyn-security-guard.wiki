# Roslyn ​​Security Guard installation

​​In order to **use**, **activate** or **update** Dot​​Net Security Guard ruleset for a C# project on Visual Studio, you have to do the following:

## Part 1 - How to generate the analyzer
1. Download the latest version of the **Roslyn Security Guard** at ​​https://github.com/dotnet-security-guard/roslyn-security-guard​​​​​​​​​​​​​​​
2. Open the **Roslyn Security Guard** project
3. In the **Solution Explorer**, right click on **RoslynSecurityGuard.vsix** and set as **Start Up Project**
4. Build the project in order to compile the analyzer's DLL

## Part 2 - How to use the analyzer
1. Open the project in which you want to test the **Roslyn Security Guard** rule set
2. In the **Solution Explorer**, drill down in the tree to __*.csproj/References/Analyzers__ then right click on **Analyzers** and **Add Analyzers...**
3. Browse to the **RoslynSecurityGuard.dll** and **Add** the library to the project. Make sure that the analyzer is selected before pressing **OK**
4. In the **Solution Explorer**, drill down in the tree to __*.csproj/References/Analyzers__ then right click on **Analyzers** and click on **Open Active Rule Set**
5. Click on the checkbox in order to activate the **RoslynSecurityGuard** analyzer. I recommend to deactivate the other rule sets.
6. Repeat steps 3 and 4 for every __*.csproj__ file in the **Project Solution**
7. At this point, you have to unload all the __*.csproj__ files in the **Project Solution**
    * Select all the __*.csproj__ files under the **Project Solution**
    * Right click, then **Unload project**
    * Then you reselect all of them, right click and **Reload project**
8. Finally, in the **Analyze** tab, **Run Code Analysis > On Solution**