notes- 

1/ how to create a project
dotnet new webapi -n API -controllers

dotnet new  => framework add command syntax
webapi => is a template 
-n => stands for name
API => name of the template
-controllers => api initiate points (default)

==================================================================
2/ how to create class libraries
dotnet new classlib -n Domain
dotnet new classlib -n Application
dotnet new classlib -n Persistance
dotnet new classlib -n Infrastructure

==================================================================
3/ how to bind all the projects into a solution file
dotnet sln add (name)
dotnet sln add Domain
dotnet sln add Application
dotnet sln add Infrastructure
dotnet sln add API
==================================================================
