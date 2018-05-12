### Intro
Visual Studio solution files use a custom configuration language.

### Format
#### File Header
All solution files must start with the version header 
```
Microsoft Visual Studio Solution File, Format Version xx.xx
```
where `xx.xx` is the version of the configuration language to use.  

The various versions and their associated Visual Studio Versions are listed below.

| Visual Studio Version  | Solution Format Version |
| -----------------------| ----------------------- |
| 2003                   | 8.00                    |
| 2005                   | 9.00                    | 
| 2008                   | 10.00                   | 
| 2010                   | 11.00                   | 
| 2013                   | 12.00                   | 
| 2015                   | 12.00                   | 
| 2017                   | 12.00                   | 

#### File content
A Solution file can contain one or more `Project` declarations, that specify the project type, name and unique ID.
These declarations start with the `Project("...") = ...` statement and end with `EndProject`.  

An example declaration is `Project("{Project-Type-GUID}") = "Project-Name", "Project-Path.extension", "{Project-GUID}"`  

The project GUID states the type of the project. Common ones are listed below (along with the appropriate project file extensions)

| Project Type  | GUID                                     | File extension |
| ------------- | ---------------------------------------- | -------------- |
| C#            | `{FAE04EC0-301F-11D3-BF4B-00C04F79EFBC}` | `.csproj`      |
| C++           | `{8BC9CEB8-8B4A-11D0-8D11-00A0C91BC942}` | `.vcxproj`     |
| VB            | `{F184B08F-C81C-45F6-A57F-5ABD9991F28F}` | `.vbproj`      |
| F#            | `{F2A71F9B-5D33-465A-A702-920D77279786}` | `.fsproj`      |

A full list is available [here](https://github.com/DontBelieveMe/nx-build/wiki/Visual-Studio-Project-type-GUIDs)

A full example of a whole project declaration would be  
```
Project("{8BC9CEB8-8B4A-11D0-8D11-00A0C91BC942}") = "MainProject", "MainProject.vcxproj", "{8CDD8387-B905-44A8-B5D507BB50E05BEA}"  
EndProject
```  
For a C++ project, with the name `MainProject`.

There can be multiple of these declarations after each other (to denote multiple projects) all at root level of the file (e.g. Not inside any other tags such as `Global` etc...)

### Example solution file.
```
Microsoft Visual Studio Solution File, Format Version 12.00
Project("{F184B08F-C81C-45F6-A57F-5ABD9991F28F}") = "ProjectName", "ProjectPath.vcxproj", "{8CDD8387-B905-44A8-B5D507BB50E05BEA}"  
EndProject  
Global  
  GlobalSection(SolutionNotes) = postSolution  
  EndGlobalSection  
  GlobalSection(SolutionConfiguration) = preSolution  
       ConfigName.0 = Debug  
       ConfigName.1 = Release  
  EndGlobalSection  
  GlobalSection(ProjectDependencies) = postSolution  
  EndGlobalSection  
  GlobalSection(ProjectConfiguration) = postSolution  
   {8CDD8387-B905-44A8-B5D5-07BB50E05BEA}.Debug.ActiveCfg = Debug|x86  
   {8CDD8387-B905-44A8-B5D5-07BB50E05BEA}.Debug.Build.0 = Debug|x86  
   {8CDD8387-B905-44A8-B5D5-07BB50E05BEA}.Release.ActiveCfg = Release|x86  
   {8CDD8387-B905-44A8-B5D5-07BB50E05BEA}.Release.Build.0 = Release|x86  
  EndGlobalSection  
  GlobalSection(ExtensibilityGlobals) = postSolution  
  EndGlobalSection  
  GlobalSection(ExtensibilityAddIns) = postSolution  
  EndGlobalSection  
EndGlobal
```
